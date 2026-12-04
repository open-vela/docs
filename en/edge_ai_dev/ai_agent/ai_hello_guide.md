# ai_hello Example Application

\[ English | [简体中文](../../../zh-cn/edge_ai_dev/ai_agent/ai_hello_guide.md) \]

> This guide uses ai_hello as a minimal reference example to show how a native application calls ai_agent through the velaclaw client SDK.
>
> For general development topics, see the [ai_agent Application Development Quick Start](./ai_agent_quickstart.md); for a full application, see the [mini_memo Example Application](./mini_memo_guide.md).

## I. Overview

### 1. What This Guide Helps You With

ai_hello is a ~300 line LVGL application: three buttons on the screen, tap one and the question goes to ai_agent, a few seconds later the answer is shown. If you want to add AI to your own native application, this guide shows you:

- **how few calls are needed**: `velaclaw_client_open()` once, `velaclaw_ask()` per question;
- **three traps you will hit**: the reply callback is not on the UI thread, the SDK has no timeout, and the whole system has one LVGL;
- **what you have to write yourself**: UI, timeout, system role, CJK font.

> 💡 ai_hello is not a product, it is the shortest working path. Read it first, then mini_memo becomes much easier.

### 2. What ai_hello Demonstrates

| Topic | How ai_hello does it | What you can reuse |
| ----- | -------------------- | ------------------ |
| Calling the LLM | `velaclaw_client_open()` + `velaclaw_ask()` with an async callback | Any one-round question/answer flow |
| Thread model | The callback runs on an ai_agent thread and only copies text into a locked buffer; an `lv_timer` hands it to the LVGL thread | Any "background thread produces data, UI thread consumes" case |
| Own timeout | The SDK never reports a timeout, the app times out after 30 s | Fallback when the agent is not running or the network is down |
| External role | Reads `/data/ai_hello_persona.txt` before every ask, so `echo` changes it | Keeping the AI role out of the firmware |
| CJK text | `lv_freetype_font_create()` on MiSans, with one path per target | Showing Chinese in LVGL |

### 3. Application Summary

- **UI**: status line on top, three preset question buttons, wrapping answer area below.
- **Flow**: tap → `Thinking...` → answer text; taps during a pending question are ignored.
- **Errors**: cannot connect, send failure and 30 s timeout are reported in the status line.
- **Unattended test**: `ai_hello "question"` asks once at startup, no touch needed.

### 4. Source Location

```plaintext
Repo:   https://github.com/open-vela/packages_demos
Branch: dev-ai-contest-2026
Dir:    ai_hello/

ai_hello/
├── ai_hello_main.c    # everything: UI, SDK calls, callback and timeout
├── Kconfig            # AI_HELLO switch, program name, stack size (40960)
├── Makefile           # Make build, used by the board
├── Make.defs          # adds the directory to the apps build
└── CMakeLists.txt     # CMake build, used by the emulator
```

> Source (relative path, opens inside the repo): [packages_demos/ai_hello](../../../../../../packages_demos/tree/dev-ai-contest-2026/ai_hello)

## II. Building an Application on the ai_agent Framework

### 1. openvelaClaw Client: two steps to an answer

The header is `packages/ai_agent/include/velaclaw/client.h`, three functions in total:

```c
velaclaw_client_t *c = velaclaw_client_open("ai_hello");  /* once at startup */

velaclaw_ask_req_t req = { .text = prompt };
velaclaw_ask(c, &req, ask_done_cb, NULL);   /* returns at once; callback gets the answer */
```

Callback prototype: `void (*cb)(int status, const char *text, void *cookie)`.

- `status == 0` means `text` is the answer, anything else is a failure;
- `text` is only valid until the next outbound message, copy it if you keep it;
- one `ask` produces exactly one callback.

### 2. The Callback Runs on an Agent Thread

`ask_done_cb()` is called by an ai_agent outbound thread, while LVGL may only be touched from the UI thread, so the callback must not call `lv_*`. ai_hello hands over instead:

```c
/* agent thread: copy only */
static void ask_done_cb(int status, const char *text, void *arg)
{
  pthread_mutex_lock(&g_lock);
  snprintf(g_pending, sizeof(g_pending), "%s", text ? text : "(no reply)");
  g_has_pending = true;
  pthread_mutex_unlock(&g_lock);
}

/* LVGL thread: polled by an lv_timer every 100 ms */
static void poll_reply_cb(lv_timer_t *timer)
{
  pthread_mutex_lock(&g_lock);
  if (g_has_pending)
    {
      g_has_pending = false;
      lv_label_set_text(g_reply, g_pending);
    }

  pthread_mutex_unlock(&g_lock);
}
```

### 3. No Timeout in the SDK, the App Keeps Time

`velaclaw_ask_req_t.timeout_ms` is currently ignored, and when ai_agent is not running `velaclaw_ask()` still returns success while the callback never fires. ai_hello checks it in the UI timer:

```c
if (g_busy && lv_tick_elaps(g_ask_tick) > ASK_TIMEOUT_MS)   /* 30 s */
  {
    g_busy = false;
    lv_label_set_text(g_status, "Timeout: check ai_agent, network and API key");
  }
```

### 4. The System Role Lives in a File

Before each ask it reads `/data/ai_hello_persona.txt`; if missing or empty the default role is used ("a friendly assistant, answer in Chinese, within 60 characters"). The role can therefore be changed without rebuilding:

```text
nsh> echo "You are a pirate captain. Answer like one." > /data/ai_hello_persona.txt
```

### 5. CJK Text Needs a Font You Supply

LVGL's built-in fonts only cover Latin, so CJK text uses FreeType with a TTF:

```c
path = access(FONT_BOARD, F_OK) == 0 ? FONT_BOARD : FONT_EMULATOR;
font = lv_freetype_font_create(path, LV_FREETYPE_FONT_RENDER_MODE_BITMAP,
                               FONT_SIZE, LV_FREETYPE_FONT_STYLE_NORMAL);
```

- board: the firmware ships `/resource/fonts/MiSans-Normal.ttf`;
- emulator: push the font to `/data/font/` (see section IV).

## III. Architecture and Code Flow

### 1. Call Chain

```text
 ai_hello (LVGL thread)               ai_agent (same process, flat build)      cloud
 ──────────────────────               ───────────────────────────────────      ─────
 tap → build prompt
     │ velaclaw_ask()
     ├──────────────────────────▶ inbound queue ──▶ agent loop ──────────▶ LLM API
     │                                                 │
     │                      outbound thread dispatches the reply ◀──────────┘
     │ ◀── ask_done_cb() (agent thread)
     │ copy into the locked buffer
 lv_timer every 100 ms → update the answer label
```

### 2. Startup

```text
main()
 ├─ lv_is_initialized()  check: only one LVGL app per system
 ├─ lv_init() + lv_nuttx_init()          create the display
 ├─ load_font()                          load the CJK font (fall back to default)
 ├─ create_ui()                          buttons, status line, answer area, 100 ms timer
 ├─ ask(argv[1]) if given                unattended test
 └─ uv_run() / lv_timer_handler loop     enter the LVGL event loop
```

`velaclaw_client_open()` is deferred until the first question, so the UI still comes up when the agent is not running.

## IV. Build and Run

### 1. Kconfig

```kconfig
config AI_HELLO
	tristate "AI hello example (LVGL + velaclaw)"
	default n
	depends on GRAPHICS_LVGL && EXAMPLES_AI_AGENT_VELA

config AI_HELLO_STACKSIZE
	int "AI hello stack size"
	default 40960
```

The 40960 default matters: LVGL warns from `lv_nuttx_entry.c` when the stack is below 32768.

### 2. Two Build Systems

A native application is picked up by two build systems, both need their rules:

| Build | Used by | Files |
| ----- | ------- | ----- |
| Make | the board (`build.sh .../nsh_workshop/`) | `Makefile`, `Make.defs` |
| CMake | the emulator (`build.sh ... --cmake`) | `CMakeLists.txt` |

### 3. Running on R528 MIBOX-X1

The board config `vendor/allwinnertech/boards/r528/r528s3-mibox-x1/configs/nsh_workshop/` enables `AI_HELLO` and disables the auto-started lvgldemo and luncher_mini (they own LVGL).

```bash
nsh> ai_hello &        # background, the serial console stays usable
nsh> ai_agent          # foreground, do not add &
vela> set_wifi <ssid> <password>
vela> net_test         # wait for HTTP Status: 200
vela> set_llm deepseek <key>
```

Then tap a button on the screen.

### 4. Running on the goldfish Emulator

The stock config `vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap/` needs three edits: enable `CONFIG_AI_HELLO=y`, remove the two `CONFIG_EXAMPLES_LVGLDEMO` lines, disable `CONFIG_AI_AGENT_WEIXIN`.

```bash
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8
./emulator.sh cmake_out/vela_goldfish-arm64-v8a-ap/

adb connect 127.0.0.1:5555
adb push vendor/openvela/boards/vela/resource/font/MiSans-Normal.ttf /data/font/MiSans-Normal.ttf
```

The emulator has its own NAT network, so `set_wifi` is not needed. The font has to be pushed again after every rebuild.

## V. Troubleshooting

| Symptom | Cause | Fix |
| ------- | ----- | --- |
| `LVGL is already in use` | another GUI app owns LVGL (e.g. lvgldemo) | stop it or change the config; only one LVGL app at a time |
| Stuck at `Thinking...`, then a timeout after 30 s | agent not running, no network, wrong key | run `net_test` first, then look for `API error 401/404/429` or `net_connect` in the log |
| `Cannot connect to ai_agent` | the agent is not running, or not in the same firmware | start `ai_agent`; the SDK uses the in-process message bus |
| CJK text shows as boxes | font not loaded | board: check the firmware ships MiSans; emulator: `adb push` the font |
| `Sorry, I encountered an error.` | the LLM call failed | read the `API error` line right before it |
| The answer repeats the previous one | ai_agent's response cache (5 minutes) | ask a different question or wait for the TTL |
