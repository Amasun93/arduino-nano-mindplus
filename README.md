# Arduino Nano + Mind+ 教师编程助手

这是一个面向教师培训的独立 Skill。老师只需说明 Arduino Nano、淘宝常见杜邦线模块及希望实现的效果，它会帮助完成：

- 核对模块型号、针脚丝印和供电；
- 给出逐线接线说明；
- 生成完整 Arduino C++ 程序；
- 复用电脑上已有的 Mind+ 1.x 或 2.x 工具链进行真实编译；
- 安全识别 Nano 串口并自动烧录；
- 没有安装 Mind+ 时识别操作系统和 CPU 架构，优先走官方 1.x 安装路线。

本 Skill 不用于星核板、信号板、自研模块、ESP32、行空板或三维建模。

代码完成后会默认自动编译并检查报错：可修复的代码问题会修改后重试；检测到唯一 Arduino Nano 时直接上传；没有检测到硬件时，会提示老师接入 Nano，接入后继续自动上传。

## 已覆盖的常见器件

普通 LED、RGB LED、光敏模块、按钮、蜂鸣器、HC-SR04、DHT11、SG90、SSD1306 OLED 和低压继电器模块。

同名模块可能有不同控制器、接口、针脚或电压。老师说不出元器件名称也没关系：Skill 会每次只问一两个容易观察的问题，例如有几根针、旁边写了什么字母、外形像什么、想让它做什么，逐步帮助识别。照片只是可选帮助，不是使用门槛。

接线说明会放在醒目的 `text` 代码块中，完整程序会放在紧随其后的 `cpp` 代码块中。专业词第一次出现时会配一句生活化解释，适合第一次接触 Arduino 的老师。

## WorkBuddy 安装

1. 下载或克隆本仓库。
2. 把 `arduino-nano-mindplus` 文件夹复制到：

   `%USERPROFILE%\.workbuddy\skills\arduino-nano-mindplus`

3. 在该 Skill 目录运行：

   `python scripts/install_workbuddy_bridge.py`

4. 重启 WorkBuddy。

安装器只会在 `~/.workbuddy/mcp.json` 中新增 `arduino-nano-mindplus`，保留其他 MCP 配置并创建备份。

## Codex 安装

把 `arduino-nano-mindplus` 文件夹复制到：

`%USERPROFILE%\.codex\skills\arduino-nano-mindplus`

重新打开 Codex 后即可通过 `$arduino-nano-mindplus` 使用。

## Mind+ 规则

- 已有 Mind+ 1.x：直接复用。
- 已有 Mind+ 2.x：直接复用，不降级。
- 两者都有：使用通过 Nano 自检的现有工具链。
- 两者都没有：识别系统和 CPU 架构，优先从 [Mind+ 官方下载页](https://mindplus.cc/download.html) 准备 1.x。
- Windows x64 当前优先路线为 Mind+ V1.8.1 RC3.0。
- 官网没有明确确认的 Windows ARM 或 Apple Silicon 1.x 版本不会盲目安装。

## 安全烧录规则

- 蓝牙虚拟串口不会用于烧录。
- 只有一个明确的有线 Nano 串口时才自动选择。
- 多个候选串口时要求老师选择。
- 默认先使用 57600；只有典型 Bootloader 同步错误才尝试 115200。
- 只有写入并校验成功，才报告“烧录成功”。
- 编译成功、烧录成功和实体效果正常是三个不同验收门。

## 当前验证状态

- 33 项自动测试通过，覆盖零基础教师交互、输出格式、自动上传、无硬件等待和有限次数修复。
- Blink、光敏 LED、HC-SR04 蜂鸣器、DHT11、OLED、SG90 六个示例已使用 Mind+ Nano 工具链真实编译成功。
- WorkBuddy MCP 的初始化、工具列表和环境检查已通过烟测。
- 实体 Arduino Nano 烧录仍需在连接有线板卡后完成现场验证。

Skill 主文件：[arduino-nano-mindplus/SKILL.md](arduino-nano-mindplus/SKILL.md)
