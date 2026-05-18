# 嵌入式闭环调试流程

当遇到运行时问题（如数据解析失败、状态机卡死、传感器无输出等），按以下流程自主闭环修 bug，无需反复询问用户。

## 调试前置检查（AI 必备提问清单）

在启动自动调试流程前，AI 必须首先向用户提问并明确获取以下必要信息，确认完毕后方可开始修改代码与调试：

1. **当前待解决的具体 Bug 现象**：遇到了什么运行时异常？预期表现是什么？
2. **具体的编译命令/方式**：当前使用 CMake、Makefile 还是 Keil MDK 编译？请提供具体执行命令或工程路径。
3. **固件烧录命令及路径**：当前使用哪种烧录工具（J-Link、ST-Link 或 flymcu）？请提供可执行的烧录命令及对应固件/脚本路径。
4. **调试输出方式**：使用串口还是 RTT？
   - 串口：串口助手的实时日志保存到了本机的哪个具体文件路径？
   - RTT：确认 J-Link 已连接，使用 GDBServer + Telnet 方案读取（见下方 RTT 步骤）。

## 核心流程

**串口方案：**

```
加 printf → 编译 → 烧录 → 读串口文件 → 分析 → 定位问题 → 修改代码 → 重复
```

**RTT 方案：**

```
加 SEGGER_RTT_printf → 编译 → 烧录 → 启动 GDBServer → 读 Telnet → 分析 → 定位问题 → 修改代码 → 重复
```

> **重要**：每次读取 RTT 数据前都必须重新编译并烧录，确保固件是最新的且 MCU 重新运行后才能产生有效的 RTT 输出。即使代码未修改，也需要执行烧录步骤来 reset MCU。

## 规则

1. **先加 printf 再猜**：不要凭推测改代码，先用 printf 输出关键变量，让数据说话
2. **逐层排查**：从数据流入口到出口，每层确认是否正常，定位到第一层异常即可修复
3. **每轮只改一个点**：每轮调试只加 printf 或只修一个 bug，避免引入新问题
4. **闭环验证**：改完代码必须 编译→烧录→读输出→确认结果，不能只改不验
5. **及时清理调试代码**：问题解决后，移除临时 printf 和调试变量

## 通用步骤

### 1. 加调试输出

**串口方案** — 在目标代码位置添加：

```c
printf("var1:%d var2:%d var3:%lu\n", var1, var2, var3);
```

**RTT 方案** — 包含头文件并使用：

```c
#include "SEGGER_RTT.h"

SEGGER_RTT_printf(0, "var1:%d var2:%d var3:%lu\n", var1, var2, var3);
```

**调试变量命名建议**：

- `s_debug_xxx` 作为静态调试变量
- 避免与业务变量混淆

### 2. 编译固件

**CMake 工程**：

```bash
cd d:/1_Work/2.Sino_Project/9_Surface_Panel/03_Software/Surface_Controller/project/usr/build
cmake --build .
```

**Makefile 工程**：

```bash
cd <项目目录>
make -j4
```

**Keil MDK 工程**：

```bash
& "C:\Keil_v5\UV4\UV4.exe" -b "<工程文件路径>.uvprojx" -j0
```

### 3. 烧录

**J-Link**：

```bash
"/c/Program Files/SEGGER/JLink_V826/JLink.exe" -CommandFile "d:/1_Work/2.Sino_Project/9_Surface_Panel/03_Software/Surface_Controller/ai_debug/jlink_flash.jlink"
```

烧录脚本 `.jlink` 模板：

```
device STM32H750VB
si SWD
speed 4000
loadfile D:\1_Work\2.Sino_Project\9_Surface_Panel\03_Software\Surface_Controller\project\usr\build\output\Template.elf
r
g
exit
```

**ST-Link**：

```bash
& "<ST-LINK安装路径>\ST-LINK_CLI.exe" -c SWD -p "<固件路径>.hex" -Rst
```

**串口烧录（bootloader）**：

```bash
& "<工具路径>\flymcu.exe" -com<端口号> -baud 115200 -w "<固件路径>.bin" 0x08000000 -v -RST
```

### 4. 读取调试数据

#### 方案 A：串口

```powershell
# 读取串口输出文件最后 100 行
Get-Content "<串口输出文件路径>" -Tail 100
```

#### 方案 B：RTT（无需额外硬件）

**前提**：工程已集成 `SEGGER_RTT.c` / `SEGGER_RTT_printf.c`。

**Step 1 — 后台启动 JLink GDB Server：**

```bash
"/c/Program Files/SEGGER/JLink_V826/JLinkGDBServerCL.exe" -device STM32H750VB -if SWD -speed 4000 -port 2331 -RTTTelnetPort 19021 -noLocalhostOnly &
```

**Step 2 — 通过 Telnet 读取 RTT 数据：**

```powershell
$client = New-Object System.Net.Sockets.TcpClient
$client.Connect("127.0.0.1", 19021)
$stream = $client.GetStream()
$stream.ReadTimeout = 8000
$buf = New-Object byte[] 8192
$total = ""
try { while($true) { $n = $stream.Read($buf, 0, 8192); if($n -eq 0) { break }; $total += [System.Text.Encoding]::UTF8.GetString($buf, 0, $n) } } catch {}
$client.Close()
$total
```

**注意事项**：

- GDB Server 启动后保持后台运行，烧录和读取 RTT 共用同一个 J-Link 连接
- RTT 控制块地址可通过 `arm-none-eabi-nm <固件>.elf | grep _SEGGER_RTT` 确认

### 5. 分析数据定位问题

根据业务逻辑分析输出：

- 状态机卡死 → 检查状态转移条件
- 数据异常 → 检查数据来源和解析逻辑
- 通信失败 → 检查通信协议和时序

**调试信息设计原则**：

- 每行包含时间戳或序号，便于追溯
- 变量名与代码一致，便于对照
- 异常分支单独标记

### 6. 修改代码并重复

定位到问题后：

- 修改相关常量或逻辑
- 重新编译烧录验证
- 确认问题是否解决

## 闭环标准

每轮调试必须确认：

1. 编译无错误
2. 烧录成功
3. 串口或 RTT 有新数据输出
4. 观察到预期变化

只有满足以上 4 点才算一轮闭环完成。

## 常见问题快速定位

| 现象         | 可能原因                         | 排查方向                       |
| ------------ | -------------------------------- | ------------------------------ |
| 无串口输出   | 波特率不匹配、串口未初始化       | 检查初始化代码和配置           |
| 输出乱码     | 编码格式、波特率错误             | 核对编码和波特率               |
| 数据解析失败 | 协议格式、字节序                 | 对比协议文档                   |
| 状态机卡死   | 条件未满足、死循环               | 检查状态转移条件               |
| 数值异常     | 溢出、单位错误、数据源问题       | 检查数据来源和计算逻辑         |
| RTT 无输出   | GDB Server 未启动、J-Link 未连接 | 检查 GDB Server 日志和连接状态 |
| RTT 连接超时 | 端口被占用、防火墙拦截           | 检查 RTT Telnet 端口是否可用   |

## AI 读取 RTT 信息 — 严格执行流程

当用户要求查看 RTT 信息时，AI 必须严格按以下步骤顺序执行，不可跳过任何步骤：

### 路径配置（方便更换）

```
JLink安装路径:    /c/Program Files/SEGGER/JLink_V826
烧录脚本路径:     d:/1_Work/2.Sino_Project/9_Surface_Panel/03_Software/Surface_Controller/ai_debug/jlink_flash.jlink
编译目录:         d:/1_Work/2.Sino_Project/9_Surface_Panel/03_Software/Surface_Controller/project/usr/build
目标芯片:         STM32H750VB
RTT Telnet端口:   19021
GDB Server端口:   2331
```

### 执行步骤

**Step 1 — 编译**

```bash
cd d:/1_Work/2.Sino_Project/9_Surface_Panel/03_Software/Surface_Controller/project/usr/build && cmake --build .
```

**Step 2 — 烧录（必须在读RTT前执行，确保MCU复位）**

```bash
"/c/Program Files/SEGGER/JLink_V826/JLink.exe" -CommandFile "d:/1_Work/2.Sino_Project/9_Surface_Panel/03_Software/Surface_Controller/ai_debug/jlink_flash.jlink"
```

**Step 3 — 启动 GDB Server（后台）**

```bash
"/c/Program Files/SEGGER/JLink_V826/JLinkGDBServerCL.exe" -device STM32H750VB -if SWD -speed 4000 -port 2331 -RTTTelnetPort 19021 -noLocalhostOnly &
sleep 3
```

**Step 4 — 读取 RTT 数据**

```powershell
$client = New-Object System.Net.Sockets.TcpClient
$client.Connect("127.0.0.1", 19021)
$stream = $client.GetStream()
$stream.ReadTimeout = 8000
$buf = New-Object byte[] 8192
$total = ""
try { while($true) { $n = $stream.Read($buf, 0, 8192); if($n -eq 0) { break }; $total += [System.Text.Encoding]::UTF8.GetString($buf, 0, $n) } } catch {}
$client.Close()
$total
```

**Step 5 — 关闭 GDB Server**

```bash
taskkill //F //IM JLinkGDBServerCL.exe
```

### 无数据时的处理

如果 Step 4 读取到的数据为空或仅有 SEGGER 头信息而无业务输出：

1. 关闭 GDB Server
2. 从 Step 1 重新开始整个流程
3. 最多重试 3 次
4. 3 次仍无数据则报告用户，可能原因：J-Link未连接、MCU未运行、RTT控制块未初始化
