# openvela 快应用调用端侧 AI Agent（@system.velaclaw）教程

\[ [English](../../../en/app_dev/quickapp/quickapp_velaclaw.md) | 简体中文 \]

> 本教程介绍如何在快应用中通过 `@system.velaclaw` 调用端侧 AI Agent 能力（如自然语言问答），实现从环境配置、编译、部署到调用的完整流程。

## 一、简介

`velaclaw` 是 openvela 提供的一个快应用 feature，它让快应用（JS 应用）可以直接调用端侧 **ai_agent** 的能力。通过 `@system.velaclaw`，你的快应用只需几行代码就能向 AI 提问并获得回复（例如「北京今天天气怎么样」），无需自己实现对话通道。

**适用场景**：语音助手、智能问答、信息查询等需要 AI 对话能力的快应用。

**最终效果**：快应用调用 `velaclaw.ask()` 发送问题，AI Agent 处理后返回回复，并在应用中展示。

## 二、前置条件

开始前，请先完成以下环境准备：

- 快应用开发与运行环境，请参见[快应用开发指南（AI 工作流）](./quickapp_ai_workflow.md)。
- 一个可用的大模型 API（本教程以 **Xiaomi MiMo** 为例，其他兼容的大模型亦可）。

> 本教程以 `vela_goldfish-arm64-v8a-ap` 模拟器为例进行说明。

## 三、开启所需配置

在 openvela 模拟器编译环境中，通过 `menuconfig` 确保开启以下配置项。配置分为「快应用环境」与「velaclaw feature」两组：

### 1、快应用环境配置

```
CONFIG_FEATURE_FRAMEWORK=y       # 启用 Feature Framework
CONFIG_INTERPRETERS_QUICKJS=y    # 启用 QuickJS 解释器
CONFIG_LIBASH=y                  # 启用 libash 库
CONFIG_LIBUV_EXTENSION=y         # 启用 libuv 扩展
CONFIG_LIB_YOGA=y                # 启用 Yoga 布局库
CONFIG_LV_USE_QRCODE=y           # 启用 LVGL 二维码支持
CONFIG_LV_USE_VECTOR_GRAPHIC=y   # 启用 LVGL 矢量图形
CONFIG_PROTOBUF_C=y              # 启用 protobuf-c
CONFIG_QUICKAPP=y                # 启用快应用框架
CONFIG_QUICKAPP_LOG_LEVEL=0      # 快应用日志级别（0=DEBUG 1=INFO 2=WARNING 3=ERROR 4=ALERT 5=OFF）
CONFIG_QUICKAPP_VAPP=y           # 启用快应用 VAPP
CONFIG_SYSLOG_CONSOLE=y          # 启用 syslog 控制台输出
CONFIG_UTILS_CURL=y              # 启用 curl 工具
```

### 2、velaclaw feature 配置

```
CONFIG_EXAMPLES_AI_AGENT_VELA=y      # 启用 ai_agent 示例
CONFIG_FEATURE_SYSTEM_VELACLAW=y     # 启用 velaclaw feature
CONFIG_MQ_MAXMSGSIZE=4096            # 消息队列最大消息大小设为 4096
```

## 四、编译

在 openvela 工程根目录执行编译（以 goldfish 模拟器为例）：

```bash
# 进入 menuconfig 调整配置（按需）
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8 menuconfig

# 编译
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8
```

**改了配置后必须先清理再编译**：通过 `menuconfig` 调整配置（或修改了 defconfig）后，需先清理构建缓存再编译，否则 openvela 的 CMake 缓存会沿用旧配置、导致新开启的配置项不生效：

```bash
rm -rf cmake_out/vela_goldfish-arm64-v8a-ap
```

其他常用命令：

```bash
# 保存当前配置到 defconfig
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8 savedefconfig

# 清理
./build.sh vendor/openvela/boards/vela/configs/goldfish-arm64-v8a-ap --cmake -j8 distclean
```

## 五、运行与部署

### 1、启动模拟器

```bash
./emulator.sh cmake_out/vela_goldfish-arm64-v8a-ap/
```

`emulator.sh` 会占用当前终端，请**另开一个终端**执行后续 `adb` 命令。

### 2、放置字体与应用包

本节以示例应用包 `com.application.lyra.demo.debug.1.0.0.rpk` 为例（请替换为你自己应用的 rpk 文件名，包名需与 `manifest.json` 中的 `package` 字段一致）。`rpk` 是快应用的安装包，本质为 zip 包，解压后放到设备的 `/data/app/<包名>/` 下运行。

> 附件下载：[示例 RPK 应用包](attachment/com.application.lyra.demo.debug.1.0.0.rpk) | [字体包 font.zip](attachment/font.zip)

**应用包统一放在板级数据目录**，打包时随固件一起写入 `/data`。板级数据目录的路径是 `vendor/allwinnertech/lichee/board/<芯片>/<板型>/data/usrdata/`，以 R528 MIBOX-X1 为例：

```bash
# 在 openvela 工程根目录执行
BOARD_DATA=vendor/allwinnertech/lichee/board/r528s3/mibox-x1_nand/data/usrdata

# 1. 解压 rpk 到板级目录的 app/<包名>/ 下（目录名必须是完整包名）
mkdir -p $BOARD_DATA/app/com.application.lyra.demo
unzip -o docs/zh-cn/app_dev/quickapp/attachment/com.application.lyra.demo.debug.1.0.0.rpk \
  -d $BOARD_DATA/app/com.application.lyra.demo

# 2. 字体：板级目录已自带 font/ 时可跳过；没有时解压 font.zip 到板级目录
#    （不要加 -d font，font.zip 内已自带 font/ 目录，多加一层会导致中文显示为方框 □）
ls $BOARD_DATA/font || (cd $BOARD_DATA && unzip /path/to/font.zip)

# 3. 重新打包固件
cd vendor/allwinnertech/lichee
pack
```

> 注意：
>
> - 不要放到 `board/common/data/UDISK/`。板级目录 `data/usrdata` 存在时，打包脚本只使用板级目录，`common/data/UDISK` 不会被打进镜像。
> - 打包日志里能看到 `Object …/usrdata/app/<包名> is a directory`，说明应用已打进 `usrdata` 分区。
> - 重新烧录会覆盖 `/data`，烧录后需要重新执行一次 `set_llm`。

在 goldfish 模拟器上调试时没有板级目录，可以用 adb 推送到同样的路径（在宿主机另开一个终端执行）：

```bash
cd docs/zh-cn/app_dev/quickapp/attachment
unzip font.zip
adb push ./font /data/
unzip com.application.lyra.demo.debug.1.0.0.rpk -d com.application.lyra.demo
adb push com.application.lyra.demo /data/app/com.application.lyra.demo
```

### 3、连接网络

goldfish 模拟器通过虚拟以太网（eth0）自动获得网络连接，**无需手动配置，此步骤可跳过**。`ai_agent` 启动时会自动执行 `ifup eth0`。

开发板（带 Wi-Fi 模块）在 `nsh>` 提示符下按以下顺序连接 Wi-Fi，**每次上电都要重新执行**。请使用 2.4 GHz 网络：

```bash
# 第一步：扫描周围热点，确认目标 AP 可见
wapi scan wlan0
sleep 3
wapi scan_results wlan0

# 第二步：设置工作模式为 Station（Managed）
wapi mode wlan0 2

# 第三步：设置密码（必须在设置 SSID 之前！）
wapi psk wlan0 "<password>" 3 2

# 第四步：设置 SSID（设置后会立即触发连接）
wapi essid wlan0 "<ssid>" 1

# 第五步：等待认证握手完成
sleep 8

# 第六步：DHCP 获取 IP
renew wlan0

# 第七步：验证
ifconfig
ping www.baidu.com
```

`ifconfig` 中 `wlan0` 有 IP 地址、`ping` 能解析域名并收到回复，说明网络和 DNS 都正常。如果 `ping` 提示域名解析失败，再执行一次 `renew wlan0`。

> Wi-Fi 密码属于私人信息，截图或贴日志前请先遮住。

### 4、校准系统时间

联网后请先确认系统时间。开发板每次上电时间都从 1970 年开始，开机自带的 NTP 校时（`ntpcstart`）在 Wi-Fi 连上之前启动，常常没有校准成功：

```bash
date
```

如果显示的不是当前时间，先尝试重新 NTP 校时，仍不正确再手动设置：

```bash
ntpcstop
ntpcstart
sleep 5
date

# 仍不是当前时间时，手动设置（改成当天日期和时间）
date -s "Dec 01 15:00:00 2026"
```

**不校时的后果**：ai_agent 在 TLS 握手前发现时间早于 2024 年，会把系统时钟直接改到 2026 年。第一次请求的耗时会被算成几十年，即使大模型已经正常返回，也会显示「请求超时，LLM 响应时间过长」。

### 5、配置大模型（LLM）

以下命令在 NSH 终端中输入（模拟器为 `goldfish-armv8a-ap>` 提示符，开发板为 `nsh>` 提示符）。先以前台方式启动 ai_agent，在 `vela>` 提示符下完成大模型配置。`set_llm` 等命令只能在 `vela>` 下输入，在 `nsh>` 下会提示 `command not found`：

```bash
ai_agent
```

等待出现 `vela>` 提示符后，输入以下命令配置大模型：

**方式一：Token Plan 套餐用户（tp- 开头的 key）**

```bash
set_llm https://token-plan-cn.xiaomimimo.com/v1 <model> tp-你的套餐KEY
```

**方式二：按量付费用户（sk- 开头的 key）**

```bash
set_llm https://api.xiaomimimo.com/v1 <model> sk-你的API_KEY
```

> `<model>` 请填写你的账户支持的模型名称，具体值请参考 [MiMo 官方文档](https://platform.xiaomimimo.com/docs/zh-CN/integration/claudecode) 或 [订阅管理](https://platform.xiaomimimo.com/console/token-plan) 页面。提示：在 `vela>` 下输入 `set_llm`（不带参数）可查看完整用法说明。

所有配置（`set_llm`、`set_tavily_key` 等）会**自动持久化保存在设备的 `/data/ai_agent/config/` 目录**，重启 ai_agent 进程或虚拟机后自动加载，无需重复配置。仅当**重新执行 clean build**（重生成 `vela_data.bin`、丢弃 `userdata-qemu.img`）、重刷固件或清空 `/data` 分区时才会丢失，届时需要在 `vela>` 中重新 set 一次。可在 `vela>` 中通过 `config_show` 查看当前已配置项（key 会脱敏显示）。

**配置搜索 Key（可选，不配也能正常使用）**：大模型（`set_llm` 配置的）只能回答其训练知识范围内的问题，**无法获取实时信息**（如天气、新闻、股价等）。如果你的应用需要回答这类实时问题，需额外配置 Tavily 搜索 API Key——**Tavily 是面向 AI 的联网搜索服务**，配置后 ai_agent 即可在回答前先联网搜索、再让大模型基于搜索结果作答。只做普通对话、不需要实时信息的应用可跳过此步。

```bash
set_tavily_key <your_tavily_key>
```

> Tavily Key 需自行到 https://tavily.com 注册获取。

可以先在 `vela>` 下输入 `ask hello` 验证，看到 `[Agent]:` 后面有回复说明大模型可用。

配置完成后，输入 `quit` 退出 ai_agent，回到 NSH 提示符。请用 `quit` 而不是 `Ctrl+C`：`quit` 会正常停止各项服务，避免残留进程导致下次启动时出现 `bind() failed on port 28789`。

### 6、后台启动 ai_agent 并运行快应用

开发板开机后会自动启动一个 LVGL 示例程序（开机脚本 `rcS` 中的 `lvgldemo`）。它和快应用会同时绘制屏幕，导致显示异常，**启动快应用之前要先结束它**。然后将 ai_agent 以后台方式启动，**必须加 `< /dev/null`**，再启动快应用：

```bash
# 开发板：结束开机自启的 LVGL 示例（模拟器上跳过）
ps                  # 找到 lvgldemo 的 PID，一般是 28
kill -9 28          # 把 28 换成实际的 PID

ai_agent < /dev/null &
# 等日志出现 "AI Agent ready" 后按一次回车，确认回到 NSH 提示符
vapp hap://app/com.application.lyra.demo
```

- 为什么要加 `< /dev/null`：ai_agent 内有一个命令行线程（`vela>`）一直读取标准输入。只用 `ai_agent &` 时，这个线程会和 NSH 抢同一个串口输入，你输入的命令被拆散或被 `vela>` 读走，看起来像板子卡死，只能重启。加上 `< /dev/null` 后，命令行线程读到空输入后退出，不再占用串口；对话服务和快应用的消息通道不受影响。
- 不要用前台方式运行 ai_agent 后再按 `Ctrl+C` 回到 NSH 启动快应用：`Ctrl+C` 会结束 ai_agent，快应用发出的请求无人处理，界面会一直停在等待状态。
- `vapp` 只能在 NSH 提示符下运行，在 `vela>` 下会提示 `Unknown command`。
- LVGL 示例每次上电都会自动启动，所以每次开机后都要先 `kill` 一次。

## 六、在快应用中调用 velaclaw

> 接口规格以 [Xiaomi Vela 官方文档 — system.velaclaw](https://iot.mi.com/vela/quickapp/zh/features/other/velaclaw.html) 为准，本节给出常用调用方式。

上面运行的是示例应用。如果你要在自己的快应用中使用 velaclaw，核心调用方式如下（该调用代码属于应用源码，需在编译打包前写入你的快应用工程）：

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

- `query`：要向 AI 提出的问题。
- `success`：成功回调，`res.reply` 为 AI 的回复内容。
- `fail`：失败回调，`code` 为错误码。
- `complete`：调用结束回调（无论成功失败都会触发）。

也支持 Promise 方式调用：

```javascript
const res = await velaclaw.ask({ query: '今天天气怎么样' })
console.log('AI reply:', res.reply)
```

**错误码：**

| code | 说明                             |
| ---- | -------------------------------- |
| 200  | 系统通用错误                     |
| 202  | 参数错误（query 缺失或类型错误） |
| 203  | 功能不支持（设备不支持 AI 能力） |
| 204  | 请求超时（AI Agent 响应超时）    |
| 1000 | AI 服务不可用                    |
| 1001 | 对话内容被拒绝（内容安全策略）   |

## 七、常见问题

- **快应用启动后无 AI 回复，一直在等待**：确认 `ai_agent` 已用 `ai_agent < /dev/null &` 在后台运行，且已通过 `set_llm` 正确配置大模型。日志里应能看到 `[agent] Quickapp request: ...`，没有这一行说明 ai_agent 没有运行。
- **快应用界面显示异常（画面重叠、闪烁或不刷新）**：开机自启的 LVGL 示例还在运行。用 `ps` 找到 `lvgldemo` 的 PID，`kill -9 <PID>` 后重新启动快应用。
- **板子输入命令没反应，像是卡死**：用了 `ai_agent &` 而没有加 `< /dev/null`，ai_agent 的命令行线程在和 NSH 抢串口输入。重启后改用 `ai_agent < /dev/null &`。
- **提示「请求超时，LLM 响应时间过长」**：多数是系统时间没校准（见第五节第 4 步），校时后重新提问即可。
- **日志出现 `net_connect ... ret=0x52`**：域名解析失败。检查 `ifconfig` 中 `wlan0` 是否有 IP，`ping www.baidu.com` 是否能解析，必要时重新执行 `renew wlan0`。
- **联网类问答失败**：确认网络可用，并已配置 `set_tavily_key`（如需联网搜索）。
- **应用无法加载**：确认应用包已解压到板级目录 `data/usrdata/app/包名/` 并重新打包烧录（模拟器为 `/data/app/包名/`），且目录名与 `manifest.json` 中的 `package` 字段一致。

## 八、相关仓库

- [packages_ai_agent](../../../../../../packages_ai_agent/tree/dev-ai-contest-2026)
- [frameworks_runtimes_feature](../../../../../../frameworks_runtimes_feature/tree/dev-ai-contest-2026)
- [goldfish ARM64 模拟器 ai_agent 与快应用 velaclaw 集成指南](../../../../../../packages_ai_agent/tree/dev-ai-contest-2026/defconfigs/goldfish-arm64-v8a-ap)
