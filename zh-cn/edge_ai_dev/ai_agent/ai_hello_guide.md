# ai_hello 应用介绍

\[ [English](../../../en/edge_ai_dev/ai_agent/ai_hello_guide.md) | 简体中文 \]

> 本文以 ai_hello 为参考示例，展示一个最小的原生应用怎么用 velaclaw client SDK 调用 ai_agent。
>
> 通用开发知识（环境搭建、架构、核心能力详解等）请参阅 [ai_agent 应用开发上手指南](./ai_agent_quickstart.md)；完整业务示例见 [mini_memo 应用介绍](./mini_memo_guide.md)。

## 一、概述

### 1、这份文档能帮到你什么

ai_hello 是一个约 300 行的 LVGL 应用：屏幕上三个按钮，点一下把问题交给 ai_agent，几秒后把大模型的回答显示回来。如果你要在自己的原生应用里接 AI，这份文档帮助你：

- **看清最少需要几次调用**：`velaclaw_client_open()` 一次，`velaclaw_ask()` 每次提问一次
- **避开三个必踩的坑**：回调不在 UI 线程、SDK 没有超时、全系统只有一个 LVGL
- **知道哪些部分要自己写**：界面、超时、人设、中文字体

> 💡 ai_hello 不是产品，是一条「最小的可用路径」。看懂它之后再去读 mini_memo，会容易得多。

### 2、ai_hello 展示的关键点

| 关键点 | ai_hello 中的做法 | 你能借鉴到 |
| ------ | ----------------- | ---------- |
| 调用 AI | `velaclaw_client_open()` + `velaclaw_ask()`，异步回调拿回答 | 任何需要一轮问答的场景 |
| 线程模型 | 回调运行在 ai_agent 线程，只把文本拷进加锁缓冲区；`lv_timer` 在 LVGL 线程取出来刷界面 | 任何「后台线程产生数据、UI 线程消费」的场景 |
| 超时自管 | SDK 不报超时，应用自己计时 30 秒 | agent 没启动、网络不通时的兜底 |
| 人设外置 | 每次提问前读 `/data/ai_hello_persona.txt`，`echo` 即可改 | 让 AI 的角色不写死在固件里 |
| 中文显示 | `lv_freetype_font_create()` 加载 MiSans，板子与模拟器各一个候选路径 | 需要在 LVGL 里显示中文的场景 |

### 3、应用简介

- **界面**：顶部状态行、三个预设问题按钮、下方回答区域（自动换行）
- **流程**：点按钮 → 显示 `Thinking...` → 收到回答后显示文本；提问期间重复点击被忽略
- **异常**：连不上 agent、发送失败、30 秒无回复，都在状态行给出提示
- **无人值守测试**：`ai_hello "问题"` 启动即自动问一次，不用点屏幕

### 4、代码位置

```plaintext
仓库：https://github.com/open-vela/packages_demos
分支：dev-ai-contest-2026
目录：ai_hello/

文件结构：
ai_hello/
├── ai_hello_main.c    # 全部逻辑：界面、SDK 调用、回调与超时
├── Kconfig            # AI_HELLO 开关、程序名、栈大小（默认 40960）
├── Makefile           # 开发板用的 Make 构建
├── Make.defs          # 把目录加进 apps 构建
└── CMakeLists.txt     # 模拟器用的 CMake 构建
```

> 源码（相对路径，便于在仓库内跳转）：[packages_demos/ai_hello](../../../../../../packages_demos/tree/dev-ai-contest-2026/ai_hello)

## 二、用 ai_agent 框架搭建你的应用

### 1、openvelaClaw Client：两步拿到回答

头文件是 `packages/ai_agent/include/velaclaw/client.h`，只有三个函数：

```c
velaclaw_client_t *c = velaclaw_client_open("ai_hello");  /* 启动时连一次 */

velaclaw_ask_req_t req = { .text = prompt };
velaclaw_ask(c, &req, ask_done_cb, NULL);   /* 立即返回，回答到了调 ask_done_cb */
```

回调原型：`void (*cb)(int status, const char *text, void *cookie)`。

- `status == 0` 时 `text` 是回答；非 0 时按失败处理
- `text` 在下一次出站消息前有效，要留存必须自己拷贝
- 单次 `ask` 只会触发一次回调

### 2、回调运行在 agent 线程

`ask_done_cb()` 由 ai_agent 的 outbound 线程调用，而 LVGL 只能在界面线程里操作，所以回调里**不能**调 `lv_*`。ai_hello 的做法是交接：

```c
/* agent 线程：只拷贝 */
static void ask_done_cb(int status, const char *text, void *arg)
{
  pthread_mutex_lock(&g_lock);
  snprintf(g_pending, sizeof(g_pending), "%s", text ? text : "(no reply)");
  g_has_pending = true;
  pthread_mutex_unlock(&g_lock);
}

/* LVGL 线程：lv_timer 每 100 ms 取一次 */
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

### 3、SDK 不管超时，应用自己计时

`velaclaw_ask_req_t.timeout_ms` 目前不起作用，而且 ai_agent 没启动时 `velaclaw_ask()` 依然返回成功、回调永远不会来。ai_hello 在界面定时器里判断：

```c
if (g_busy && lv_tick_elaps(g_ask_tick) > ASK_TIMEOUT_MS)   /* 30 s */
  {
    g_busy = false;
    lv_label_set_text(g_status, "Timeout: check ai_agent, network and API key");
  }
```

### 4、系统人设放在文件里

每次提问前读一次 `/data/ai_hello_persona.txt`，文件不存在或为空时用默认人设「友好的助手，用中文回答，不超过 60 个字」。这样改 AI 的角色不用重新编译：

```text
nsh> echo "你是一位海盗船长，用海盗口吻回答" > /data/ai_hello_persona.txt
```

### 5、中文显示要自己给字体

LVGL 内置字体只有拉丁字符，中文靠 FreeType 加载 TTF：

```c
path = access(FONT_BOARD, F_OK) == 0 ? FONT_BOARD : FONT_EMULATOR;
font = lv_freetype_font_create(path, LV_FREETYPE_FONT_RENDER_MODE_BITMAP,
                               FONT_SIZE, LV_FREETYPE_FONT_STYLE_NORMAL);
```

- 开发板：固件自带 `/resource/fonts/MiSans-Normal.ttf`
- 模拟器：需要把字体推到 `/data/font/`（见「四、构建与运行」）

## 三、整体架构与代码流程

### 1、调用链

```text
 ai_hello（LVGL 线程）                ai_agent（同进程，flat build）        云端
 ─────────────────────                ────────────────────────────         ────
 点按钮 → 拼 prompt
     │ velaclaw_ask()
     ├──────────────────────────▶ message_bus 入站队列 ──▶ agent loop ──▶ LLM API
     │                                                        │
     │                       outbound 线程分发回答 ◀──────────┘
     │ ◀── ask_done_cb()（agent 线程）
     │ 拷贝到加锁缓冲区
 lv_timer 每 100 ms 检查 → 刷新回答标签
```

### 2、启动流程

```text
main()
 ├─ lv_is_initialized() 检查：全系统只能有一个 LVGL 应用
 ├─ lv_init() + lv_nuttx_init()          创建显示
 ├─ load_font()                          加载中文字体（失败则用默认字体）
 ├─ create_ui()                          三个按钮 + 状态行 + 回答区 + 100 ms 定时器
 ├─ argv[1] 存在时 ask(argv[1])           无人值守测试
 └─ uv_run() / lv_timer_handler 循环      进入 LVGL 事件循环
```

`velaclaw_client_open()` 延迟到第一次提问时才调用，这样 agent 没启动也不影响界面创建。

## 四、构建与运行

### 1、Kconfig 配置

```kconfig
config AI_HELLO
	tristate "AI hello example (LVGL + velaclaw)"
	default n
	depends on GRAPHICS_LVGL && EXAMPLES_AI_AGENT_VELA

config AI_HELLO_STACKSIZE
	int "AI hello stack size"
	default 40960
```

栈默认 40960：LVGL 在 `lv_nuttx_entry.c` 里会检查栈大小，小于 32768 会打印告警。

### 2、两套构建规则

原生应用同时被两套构建系统扫描，两边都要写：

| 构建 | 用在哪 | 关键文件 |
| ---- | ------ | -------- |
| Make | 开发板（`build.sh .../nsh_workshop/`） | `Makefile`、`Make.defs` |
| CMake | 模拟器（`build.sh ... --cmake`） | `CMakeLists.txt` |

### 3、在 R528 MIBOX-X1 上运行

开发板配置 `vendor/allwinnertech/boards/r528/r528s3-mibox-x1/configs/nsh_workshop/` 已经打开 `AI_HELLO`，并关掉了开机自启的 lvgldemo 和 luncher_mini（它们会占住 LVGL）。

```bash
nsh> ai_hello &        # 后台跑，串口还能输入
nsh> ai_agent          # 前台运行，不要加 &
vela> set_wifi <Wi-Fi名称> <密码>
vela> net_test         # 看到 HTTP Status: 200
vela> set_llm deepseek <key>
```

然后点屏幕上的按钮。

### 4、在 goldfish 模拟器上运行

默认配置 `vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap/` 需要三处改动：打开 `CONFIG_AI_HELLO=y`、删掉 `CONFIG_EXAMPLES_LVGLDEMO` 两行、关闭 `CONFIG_AI_AGENT_WEIXIN`。

```bash
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8
./emulator.sh cmake_out/vela_goldfish-arm64-v8a-ap/

adb connect 127.0.0.1:5555
adb push vendor/openvela/boards/vela/resource/font/MiSans-Normal.ttf /data/font/MiSans-Normal.ttf
```

模拟器自带网络，不用 `set_wifi`。中文字体每次重新编译后都要重推。

## 五、常见问题

| 现象 | 原因 | 处理 |
| ---- | ---- | ---- |
| `LVGL is already in use` | 有别的界面应用占着 LVGL（如 lvgldemo） | 关掉那个应用或换配置，同一时间只能一个 |
| 一直停在 `Thinking...`，30 秒后提示超时 | agent 没启动、没联网、key 不对 | 先 `net_test`，再看串口里 `API error 401/404/429` 或 `net_connect` |
| `Cannot connect to ai_agent` | agent 没运行，或不在同一个固件里 | 先启动 `ai_agent`；SDK 走同进程消息总线，不能跨固件 |
| 中文显示成方块 | 字体没加载到 | 板子确认固件带 MiSans；模拟器 `adb push` 字体 |
| 屏幕显示 `Sorry, I encountered an error.` | 大模型调用失败 | 看它前面一行的 `API error` |
| 回答和上一个问题一样 | 命中了 ai_agent 的缓存（5 分钟） | 换一个问题，或等缓存过期 |
