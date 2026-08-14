---
name: arduino-nano-mindplus
description: 为教师使用经典 Arduino Nano ATmega328P 和淘宝常见杜邦线模块开发项目。只要用户提到 Arduino Nano、Mind+、杜邦线模块、LED、光敏、按钮、蜂鸣器、HC-SR04、DHT11、SG90、SSD1306 OLED，或要求写程序、说明引脚接线、编译、自动烧录、检查/安装 Mind+，就使用本 Skill。先复用已安装的 Mind+ 1.x 或 2.x；两者都没有时识别操作系统和 CPU 架构，再优先走 Mind+ 官方 1.x 下载路线。覆盖完整 Arduino/C++、逐线接线、真实编译、串口安全选择、57600/115200 Bootloader 排错和自动烧录。不用于星核板、信号板、自研模块、ESP32、行空板或三维建模。
---

# Arduino Nano + Mind+ 教师编程助手

## 运行兼容性

Windows 上通过随包 Python 桥接调用 Mind+ 1.x/2.x 工具链。WorkBuddy 需要运行 `scripts/install_workbuddy_bridge.py` 安装随包本地 MCP；安装器保留其他 MCP 配置并创建备份，安装后重启 WorkBuddy。macOS/Linux 仅提供官方 1.x 安装路由，自动编译和烧录必须在目标系统实机验证后才能报告成功。

## 边界

只处理经典 Arduino Nano ATmega328P、Mind+ 和通过杜邦线逐根连接的通用电子模块。不要调用星核板、自研模块、信号板、ESP32 或建模资料。用户说“Arduino Nano”但实物可能是 Nano Every、Nano ESP32、Nano 33、ATmega168 或其他兼容板时，先看板面型号/主芯片再继续。

## 开始顺序

1. 先调用 `nano_doctor`。没有 MCP 但能执行本地文件时，运行 `scripts/nano_mindplus_bridge.py` 的 `doctor` 请求。
2. 已安装可用 Mind+ 1.x 或 2.x时直接复用，不降级、不重复安装。
3. 两者都没有时调用 `nano_prepare_environment`：先识别系统和 CPU 架构，再按 [mindplus-installation.md](references/mindplus-installation.md) 优先准备官方 1.x。
4. 读取 [nano-board-and-pins.md](references/nano-board-and-pins.md)、[common-module-cards.md](references/common-module-cards.md) 和 [wiring-and-safety.md](references/wiring-and-safety.md)。
5. 模块需要额外库时再读 [mindplus-libraries.md](references/mindplus-libraries.md)。

## 需求确认

把老师描述的效果拆成输入、判断、输出、阈值、时序和供电。已有信息不要重复问。只有下面信息会改变接线或代码时才追问，合计最多 3 项：

- 模块的准确型号、正反面照片或针脚丝印；“显示屏”“RGB”“蜂鸣器”“光敏模块”不能自动等同于某一版本。
- 执行器的电源、额定电压和电流，尤其是舵机、电机、水泵、灯带和继电器负载。
- 非经典 Nano ATmega328P、多个串口或板面型号不清时，确认实际板型/端口。

能从清晰丝印确定的模块直接继续。不能确定协议或电压时，先给识别方法，不生成可能烧坏器件的接线。

## 编程与接线流程

1. 为每个模块建立“模块针脚 → Nano 引脚”映射，先检查供电和共地。
2. 建立引脚占用表，执行 Nano 约束：A6/A7 只作模拟输入；PWM 只用 D3/D5/D6/D9/D10/D11；I²C 为 A4/SDA、A5/SCL；D0/D1 默认留给 USB 串口。
3. 输出完整 Arduino C++，包含全部 `#include`、常量、对象、函数、`setup()` 和 `loop()`。不要给伪代码或只给片段。
4. 可调阈值和引脚集中放在代码顶部；默认 `Serial.begin(9600)` 或项目所需波特率，并输出关键状态以便课堂排错。
5. 执行器上电进入安全状态。优先用 `millis()` 实现需要并行动作的项目，避免长时间阻塞。
6. 调用 `nano_compile` 真实编译；根据结构化错误修改完整代码后重试。
7. 编译通过且老师要求烧录时调用 `nano_compile_upload`。只有一个明确的 Nano 串口时自动选择；多个串口时让老师选择一次。
8. 只有烧录器返回写入并校验成功，才说“烧录成功”。仍要把传感器/执行器表现标为待现场观察。

## 固定输出格式

按 [teacher-output-contract.md](references/teacher-output-contract.md) 交付，顺序固定为：

1. 项目效果和采用的默认值。
2. 模块身份与所需材料。
3. 第一个 `text` 代码块：断电提醒、Mind+ 主控/扩展准备、引脚占用和逐线接线，结尾提醒老师检查再通电。
4. 第二个 `cpp` 代码块：可整体编译的完整程序。
5. 编译与烧录结果。
6. 三到六个可观察验收点。
7. 只列与当前项目相关的排错步骤。

不要生成第三个编程代码块；简短命令或错误可用行内代码。

## Mind+ 与自动烧录

- Mind+ 1.x 使用其自带 `arduino-builder`，目标为 `arduino:avr:nano:cpu=atmega328`。
- Mind+ 2.x 使用其自带 `arduino-cli`，目标为 `mindplus:avr:nano:cpu=atmega328`。
- 两套后端的包目录、FQBN 和库路径不能混用。
- 默认先按当前 Mind+ Nano 配置的 57600 烧录。只有出现典型 `stk500_getsync/not in sync` 时，才尝试 115200；端口占用、设备签名异常、无设备等错误不能靠切换波特率绕过。
- 烧录前提醒断开占用 D0/D1 的外设并关闭串口监视器。
- 蓝牙串口永不作为上传端口。多个可能的 Nano 串口不能盲选。

## Mind+ 缺失处理

按用户已确认的优先级：已有 1.x 用 1.x；已有 2.x 用 2.x；两者都有时使用通过 Nano 自检的现有工具链；两者都没有才优先下载官方 1.x。

只从 `https://mindplus.cc/download.html` 及其官方 DFRobot 下载域名获取安装包。Windows x64 可准备官方 V1.8.1 RC3.0；其他系统/架构按官方页分流。官网未明确确认的 Windows ARM 或 Apple Silicon 1.x 兼容性不能盲装。下载安装包不等于安装完成；外部安装器、管理员权限、驱动安装和重启由系统界面完成，随后必须重新运行 `nano_doctor` 和 Blink 编译自检。

## 质量门槛

- 模块型号或针脚丝印足以支持接线判断；不把同名不同协议模块混为一种。
- 每根线都写模块端丝印和 Nano 端丝印，电源、地和信号不遗漏。
- LED 带限流电阻；外部电源与 Nano 共地；电机/水泵/灯带不用 Nano GPIO 直接供电。
- A6/A7、PWM、I²C、SPI、串口约束正确，引脚无重复冲突。
- 完整程序在已选择的 Mind+ Nano 工具链真实编译成功。
- 最终状态严格区分：环境已发现、安装包已下载、Mind+ 已安装、代码已编译、固件已烧录、实体效果已验证。
- 不声称没有执行过的安装、烧录或实体效果已经完成。
