# Calling the On-Device AI Agent from a Quick App (@system.velaclaw)

\[ English | [简体中文](../../../zh-cn/app_dev/quickapp/quickapp_velaclaw.md) \]

> This tutorial shows how to call on-device AI Agent capabilities (such as natural-language Q&A) from a quick app through `@system.velaclaw`, covering the whole flow from environment configuration, building and deployment to the actual call.

## I. Introduction

`velaclaw` is a quick app feature provided by openvela. It lets a quick app (a JS app) call the capabilities of the on-device **ai_agent** directly. With `@system.velaclaw`, a few lines of code are enough for your quick app to ask the AI a question and get a reply (for example, "What's the weather like in Beijing today?"), without implementing a conversation channel yourself.

**Use cases**: voice assistants, smart Q&A, information lookup and other quick apps that need AI conversation.

**End result**: the quick app calls `velaclaw.ask()` to send a question, the AI Agent processes it and returns a reply, and the app displays it.

## II. Prerequisites

Before you start, prepare the following:

- A quick app development and runtime environment. See [Quick App Development Guide (AI Workflow)](./quickapp_ai_workflow.md).
- A working LLM API (this tutorial uses **Xiaomi MiMo** as the example; other compatible LLMs also work).

> This tutorial uses the `vela_goldfish-arm64-v8a-ap` emulator as the example.

## III. Enabling the Required Configuration

In the openvela emulator build environment, make sure the following options are enabled through `menuconfig`. They fall into two groups, "quick app environment" and "`velaclaw` feature":

### 1. Quick App Environment Configuration

```
CONFIG_FEATURE_FRAMEWORK=y       # Enable the Feature Framework
CONFIG_INTERPRETERS_QUICKJS=y    # Enable the QuickJS interpreter
CONFIG_LIBASH=y                  # Enable the libash library
CONFIG_LIBUV_EXTENSION=y         # Enable the libuv extension
CONFIG_LIB_YOGA=y                # Enable the Yoga layout library
CONFIG_LV_USE_QRCODE=y           # Enable LVGL QR code support
CONFIG_LV_USE_VECTOR_GRAPHIC=y   # Enable LVGL vector graphics
CONFIG_PROTOBUF_C=y              # Enable protobuf-c
CONFIG_QUICKAPP=y                # Enable the quick app framework
CONFIG_QUICKAPP_LOG_LEVEL=0      # Quick app log level (0=DEBUG 1=INFO 2=WARNING 3=ERROR 4=ALERT 5=OFF)
CONFIG_QUICKAPP_VAPP=y           # Enable quick app VAPP
CONFIG_SYSLOG_CONSOLE=y          # Enable syslog console output
CONFIG_UTILS_CURL=y              # Enable the curl utility
```

### 2. `velaclaw` Feature Configuration

```
CONFIG_EXAMPLES_AI_AGENT_VELA=y      # Enable the ai_agent example
CONFIG_FEATURE_SYSTEM_VELACLAW=y     # Enable the velaclaw feature
CONFIG_MQ_MAXMSGSIZE=4096            # Set the maximum message queue message size to 4096
```

## IV. Building

Build from the root of the openvela project (using the goldfish emulator as the example):

```bash
# Open menuconfig to adjust the configuration (as needed)
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8 menuconfig

# Build
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8
```

**Clean before rebuilding after a configuration change**: after you change the configuration through `menuconfig` (or edit the defconfig), clear the build cache before building. Otherwise the openvela CMake cache keeps the old configuration and the newly enabled options don't take effect:

```bash
rm -rf cmake_out/vela_goldfish-arm64-v8a-ap
```

Other common commands:

```bash
# Save the current configuration to the defconfig
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8 savedefconfig

# Clean
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8 distclean
```

## V. Running and Deployment

### 1. Start the Emulator

```bash
./emulator.sh cmake_out/vela_goldfish-arm64-v8a-ap/
```

`emulator.sh` occupies the current terminal, so **open another terminal** for the `adb` commands that follow.

### 2. Place the Fonts and the App Package

This section uses the sample app package `com.application.lyra.demo.debug.1.0.0.rpk` as the example (replace it with your own app's rpk file name; the package name must match the `package` field in `manifest.json`). An `rpk` is a quick app installation package. It is essentially a zip file; extract it to `/data/app/<package name>/` on the device to run it.

> Attachment downloads: [Sample RPK app package](../../../zh-cn/app_dev/quickapp/attachment/com.application.lyra.demo.debug.1.0.0.rpk) | [Font package font.zip](../../../zh-cn/app_dev/quickapp/attachment/font.zip)

**Always place the app package in the board-level data directory**, so that packing writes it into `/data` together with the firmware. The board-level data directory is `vendor/allwinnertech/lichee/board/<chip>/<board>/data/usrdata/`. For the R528 MIBOX-X1:

```bash
# Run from the openvela project root
BOARD_DATA=vendor/allwinnertech/lichee/board/r528s3/mibox-x1_nand/data/usrdata

# 1. Extract the rpk into app/<package name>/ under the board-level directory (the directory name must be the full package name)
mkdir -p $BOARD_DATA/app/com.application.lyra.demo
unzip -o docs/zh-cn/app_dev/quickapp/attachment/com.application.lyra.demo.debug.1.0.0.rpk \
  -d $BOARD_DATA/app/com.application.lyra.demo

# 2. Fonts: skip this if the board-level directory already has font/; otherwise extract font.zip there
#    (don't add -d font: font.zip already contains a font/ directory; an extra level makes Chinese text render as boxes □)
ls $BOARD_DATA/font || (cd $BOARD_DATA && unzip /path/to/font.zip)

# 3. Pack the firmware again
cd vendor/allwinnertech/lichee
pack
```

> Notes:
>
> - Don't put it under `board/common/data/UDISK/`. When the board-level `data/usrdata` directory exists, the pack script uses only that directory, and `common/data/UDISK` doesn't go into the image.
> - The pack log shows `Object …/usrdata/app/<package name> is a directory` when the app has been packed into the `usrdata` partition.
> - Reflashing overwrites `/data`, so run `set_llm` once more after flashing.

When debugging on the goldfish emulator there is no board-level directory; push to the same path with adb instead (in another terminal on the host):

```bash
cd docs/zh-cn/app_dev/quickapp/attachment
unzip font.zip
adb push ./font /data/
unzip com.application.lyra.demo.debug.1.0.0.rpk -d com.application.lyra.demo
adb push com.application.lyra.demo /data/app/com.application.lyra.demo
```

### 3. Connect to the Network

The goldfish emulator gets a network connection automatically through a virtual Ethernet interface (eth0). **No manual configuration is needed, so you can skip this step.** `ai_agent` runs `ifup eth0` automatically when it starts.

On a development board with a WiFi module, connect to WiFi at the `nsh>` prompt in the following order. **Repeat this after every power-on.** Use a 2.4 GHz network:

```bash
# Step 1: scan nearby hotspots and make sure the target AP is visible
wapi scan wlan0
sleep 3
wapi scan_results wlan0

# Step 2: set the mode to Station (Managed)
wapi mode wlan0 2

# Step 3: set the password (must be done before setting the SSID!)
wapi psk wlan0 "<password>" 3 2

# Step 4: set the SSID (this starts the connection immediately)
wapi essid wlan0 "<ssid>" 1

# Step 5: wait for the authentication handshake to finish
sleep 8

# Step 6: get an IP address through DHCP
renew wlan0

# Step 7: verify
ifconfig
ping www.baidu.com
```

If `wlan0` has an IP address in `ifconfig` and `ping` resolves the domain name and gets replies, the network and DNS both work. If `ping` reports a name resolution failure, run `renew wlan0` again.

> Your WiFi password is private. Mask it before sharing screenshots or logs.

### 4. Set the System Time

After connecting, check the system time first. The board's clock starts from 1970 at every power-on, and the built-in NTP client (`ntpcstart`) starts before WiFi connects, so it often fails to set the time:

```bash
date
```

If it doesn't show the current time, restart NTP first; if the time is still wrong, set it manually:

```bash
ntpcstop
ntpcstart
sleep 5
date

# If it still isn't the current time, set it manually (use today's date and time)
date -s "Dec 01 15:00:00 2026"
```

**What happens if you skip this**: before the TLS handshake, ai_agent sees that the clock is earlier than 2024 and moves it straight to 2026. The first request's duration is then computed as several decades, so even when the LLM has replied normally you see "请求超时，LLM 响应时间过长" (request timed out).

### 5. Configure the LLM

Enter the following commands in the NSH terminal (the `goldfish-armv8a-ap>` prompt on the emulator, or `nsh>` on a board). First start ai_agent in the foreground, then configure the LLM at the `vela>` prompt. Commands such as `set_llm` only work at `vela>`; at `nsh>` they report `command not found`:

```bash
ai_agent
```

Once the `vela>` prompt appears, enter the following command to configure the LLM:

**Option 1: Token Plan subscribers (keys starting with tp-)**

```bash
set_llm https://token-plan-cn.xiaomimimo.com/v1 <model> tp-YOUR_TOKEN_PLAN_KEY
```

**Option 2: pay-as-you-go users (keys starting with sk-)**

```bash
set_llm https://api.xiaomimimo.com/v1 <model> sk-YOUR_API_KEY
```

> For `<model>`, fill in a model name your account supports. See the [MiMo official documentation (Chinese)](https://platform.xiaomimimo.com/docs/zh-CN/integration/claudecode) or the [subscription management](https://platform.xiaomimimo.com/console/token-plan) page for the exact values. Tip: enter `set_llm` with no arguments at `vela>` to see the full usage.

All settings (`set_llm`, `set_tavily_key` and so on) are **persisted automatically in the device's `/data/ai_agent/config/` directory** and loaded again after the ai_agent process or the virtual machine restarts, so you don't have to configure them again. They are lost only when you **run a clean build again** (which regenerates `vela_data.bin` and discards `userdata-qemu.img`), reflash the firmware or wipe the `/data` partition; in that case, set them once more at `vela>`. Use `config_show` at `vela>` to see the current settings (keys are shown masked).

**Configure a search key (optional; everything works without it)**: the LLM (the one configured with `set_llm`) can only answer questions within its training knowledge and **can't get real-time information** (such as weather, news or stock prices). If your app needs to answer such questions, also configure a Tavily search API key. **Tavily is a web search service built for AI.** Once it is configured, ai_agent can search the web before answering and let the LLM answer based on the search results. Apps that only do ordinary conversation and don't need real-time information can skip this step.

```bash
set_tavily_key <your_tavily_key>
```

> Register at https://tavily.com to get a Tavily key.

You can check the setup with `ask hello` at `vela>`; a reply after `[Agent]:` means the LLM works.

When the configuration is done, enter `quit` to exit ai_agent and return to the NSH prompt. Use `quit` rather than `Ctrl+C`: `quit` stops all services cleanly, so the next start doesn't fail with `bind() failed on port 28789` because of a leftover process.

### 6. Start ai_agent in the Background and Run the Quick App

The board starts an LVGL demo automatically at boot (`lvgldemo` in the `rcS` boot script). It draws on the screen at the same time as the quick app and causes display problems, so **stop it before starting the quick app**. Then start ai_agent in the background, **with `< /dev/null`**, and start the quick app:

```bash
# Board only: stop the LVGL demo started at boot (skip on the emulator)
ps                  # find the PID of lvgldemo, usually 28
kill -9 28          # replace 28 with the actual PID

ai_agent < /dev/null &
# Wait for "AI Agent ready" in the log, then press Enter once to get back to the NSH prompt
vapp hap://app/com.application.lyra.demo
```

- Why `< /dev/null` is needed: ai_agent has a command-line thread (`vela>`) that keeps reading standard input. With plain `ai_agent &`, that thread competes with NSH for the same serial input, so your commands get split or swallowed by `vela>`, and the board looks frozen until you reboot it. With `< /dev/null`, the command-line thread reads empty input and exits, leaving the serial port to NSH; the chat service and the quick app message channel are not affected.
- Don't run ai_agent in the foreground and then press `Ctrl+C` to go back to NSH and start the quick app: `Ctrl+C` ends ai_agent, nobody handles the quick app's requests, and the UI waits forever.
- `vapp` only runs at the NSH prompt; at `vela>` it reports `Unknown command`.
- The LVGL demo starts again at every power-on, so `kill` it after each boot.

## VI. Calling `velaclaw` from a Quick App

> The [Xiaomi Vela official documentation: system.velaclaw (Chinese)](https://iot.mi.com/vela/quickapp/zh/features/other/velaclaw.html) is the authoritative interface specification. This section shows the common ways to call it.

What you ran above is the sample app. To use `velaclaw` in your own quick app, the core call looks like this (this code is part of the app source, so add it to your quick app project before building and packaging):

```javascript
import velaclaw from '@system.velaclaw'

velaclaw.ask({
  query: '北京今天天气怎么样',
  success: function(res) {
    console.log('AI reply:', res.reply)
  },
  fail: function(data, code) {
    console.log('fail, code:', code)
  },
  complete: function() {
    console.log('complete')
  }
})
```

- `query`: the question to ask the AI.
- `success`: success callback; `res.reply` holds the AI's reply.
- `fail`: failure callback; `code` is the error code.
- `complete`: called when the call ends (fires on both success and failure).

Promise-style calls are also supported:

```javascript
const res = await velaclaw.ask({ query: '今天天气怎么样' })
console.log('AI reply:', res.reply)
```

**Error codes:**

| code | Description                                           |
| ---- | ----------------------------------------------------- |
| 200  | General system error                                  |
| 202  | Invalid parameter (query missing or of wrong type)    |
| 203  | Not supported (the device has no AI capability)       |
| 204  | Request timeout (the AI Agent timed out)              |
| 1000 | AI service unavailable                                |
| 1001 | Conversation content rejected (content safety policy) |

## VII. FAQ

- **No AI reply after the quick app starts; it keeps waiting**: make sure `ai_agent` is running in the background with `ai_agent < /dev/null &` and the LLM is configured correctly with `set_llm`. The log should show `[agent] Quickapp request: ...`; if it doesn't, ai_agent isn't running.
- **The quick app UI looks wrong (overlapping, flickering or not refreshing)**: the LVGL demo started at boot is still running. Find the PID of `lvgldemo` with `ps`, run `kill -9 <PID>`, then start the quick app again.
- **Commands get no response and the board looks frozen**: ai_agent was started with `ai_agent &` without `< /dev/null`, and its command-line thread is competing with NSH for serial input. Reboot and use `ai_agent < /dev/null &`.
- **"请求超时，LLM 响应时间过长" (request timed out)**: usually the system time wasn't set (see Step 4 of Section V). Set the time and ask again.
- **The log shows `net_connect ... ret=0x52`**: name resolution failed. Check that `wlan0` has an IP in `ifconfig` and that `ping www.baidu.com` resolves; run `renew wlan0` again if needed.
- **Questions that need the network fail**: make sure the network is available and `set_tavily_key` is configured (if web search is needed).
- **The app doesn't load**: make sure the app package was extracted to `data/usrdata/app/<package name>/` in the board-level directory and the firmware was packed and flashed again (on the emulator, `/data/app/<package name>/`), and that the directory name matches the `package` field in `manifest.json`.

## VIII. Related Repositories

- [packages_ai_agent](../../../../../../packages_ai_agent/tree/dev-ai-contest-2026)
- [frameworks_runtimes_feature](../../../../../../frameworks_runtimes_feature/tree/dev-ai-contest-2026)
- [Integration guide for ai_agent and the quick app velaclaw feature on the goldfish ARM64 emulator](../../../../../../packages_ai_agent/tree/dev-ai-contest-2026/defconfigs/goldfish-arm64-v8a-ap)
