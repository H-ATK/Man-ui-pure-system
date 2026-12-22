# AGENTS.md — Man-ui-pure-system（系统 UI 库）

> **D101（2026-12-22 用户计划：1.0 完成语言设计清单全部线路；主线先、支线后）**：**1.0 = Gate-L 核心 + 语言设计清单全部主线/支线**；支线不推给 1.x；D93/D94/D97/D98/D99、待修/工具链/文档/测试/CI/打包均属 1.0；缺一项不算 1.0；**先完成主线核心，再做支线**（支线不得提前抢 P0；修复 AI 支线排在主线核心完成之后；恢复并行需用户明确）；不新增 Gate/不改 D90/语法/测试/BOMB must；**产品/平台线不变**（编辑器 Gate-E、Pure Gate-S、嵌入式 post-Gate-E、D95、服务器完整栈 GAP-27 1.x、BOMB-01 按 D72/D96）；若把服务器/产品线也算进 1.0，需另行明确并改 D72/D96；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.24。

> **D100（2026-12-22 用户决定：Android native `.so`/JNI/NDK target 彻底取消）**：Android native target/`.so`/`--crate-type cdylib`/`#[jni]`/JNI/NDK/Bionic/Android App 打包验收全部取消；已从设计/规划/清单/当前验收/CI/TODO 移除；**不进 1.0/Gate-L/GL-11/1.x；不新开 Gate/语法；不得恢复/排期/测试/写回 Android `.so`/JNI**；历史记录仅历史；恢复需用户新决定；C ABI/WASM/RZ/VM 不变；D98 `.manpkg` 不是 `.so`；详见语言 19 §4.23。

> **D98/D99（2026-12-22 用户批准：单文件库包 `.manpkg` + 全量验证/模式强制）**：库/驱动/UI 发布 = **单文件 `.manpkg`**（源码/IR + 可选目标静态对象 + manifest/签名/SBOM；不是文件夹/通用 `.so`；静态链接进应用/编辑器/ISO/固件；源码仓不提交构建产物；发 Releases/registry）；**安装/编译/链接强制**：签名/哈希/整包内容（所有模块/依赖，不只样例/被调用函数）/预编译符号/ABI/target/模式/禁用 API/宿主 libc/CRT/动态库；编辑器只是前端，包管理器/编译器/链接器/CI 同规则；**“跑一遍库”只作补充、不是主验证**；**不是 Gate-L/Gate-E must、不新开 Gate、不改语言语法**；当前无 `.manpkg`/验证器/registry；详见语言 19 §4.21/§4.22、14 §3.7.6/§3.7.7、24 §5.7、编辑器 26.11。

> **本仓归属**：本仓 UI 库发布 = `.manpkg`（kind=ui-system，supported_modes 仅 ISO/Pure）；静态链接进系统 UI/ISO；不是 `.so`；发 Releases/registry；按 D99 全量验证；当前只有 README/设计，无实现/包。

> **D97（2026-12-22 用户批准：五模式/目标能力/库使用矩阵 + 负例测试）**：模式隔离不靠自觉/目录；项目 mode 锁定 + 库 `kind`/`supported_modes`/`requires` + 目标 profile（`platform`/`modes`/能力）+ 编译器/包管理器/链接器/编辑器/CI 多层强制；嵌入不得误用应用/系统 UI/Pure App SDK/host std/宿主 OS API；目标能力不足/未知/8-16/模式不匹配 fail-closed；负例 D97-N01..N24（编辑器 26.10）；**不是新 Gate/Gate-L/Gate-E must、不新增第六模式/语法**；实现按 GL-08/GAP-16/GAP-20/GAP-22 + 五模式；当前未实现、不宣称已保证；详见语言 19 §4.20、24 §5.6、26.10/26.7.3、compat README。
>
> **本仓归属**：本仓 UI 库按 `kind=ui-system`、`supported_modes` 仅 ISO/系统；不得用于 app/embedded/驱动；当前只记录。

> **D96（2026-12-22 用户批准：一套语言核心 + PC/嵌入式/服务器三平台分层）**：PC/桌面 = Pure+Man-App（Gate-S/P1–P5）；嵌入式 = post-Gate-E + BSP/驱动/UI + D94/D95；服务器 = 1.0 公共基础（GL-11c async/线程/TLS、GL-08 host std、C ABI/Cap/UserPtr 等）+ **完整 GAP-27 1.x**（不进 Gate-L/1.0/BOMB must）。**不新增语法/关键字/方言；不把三平台提前到 Gate-L；不改 D72/D90/ED-53/ED-55；不新开 Gate；不把服务器/嵌入式塞进 1.0 核心**；性能/安全/简洁/易用硬约束；详见语言 19 §4.19、17 §5.4、22 GAP-27、24 §5.5。
>
> **本仓归属**：本仓为系统 UI 层；D96 不改变现有系统 UI 范围；PC/桌面 UI 属 Pure 系统层；服务器控制面/嵌入式 UI 不并入；当前只记录。

> **D94（2026-12-22 用户批准：32/64 位多架构兼容，规划）**：主线核心完成后、1.0/BOMB-01 前的 1.0 兼容批次；= 可移植二进制 + **构建期 AOT 翻译官**（MIR→C / MIR→LLVM / 胖二进制）；只做 32/64 位；不默认运行时机器码翻译/VM；目标 = 板卡 profile（不只架构），解析 fail-closed、禁止静默回退；不改语言核心/语法；源码 `compat/portable-aot/`、`compat/fat-binary/`、`compat/portable-vm/`；详见语言 19 §4.17、12 §12.4.4-C、24 §5.4、14 §3.8.6。
>
> **D95（2026-12-22 用户批准：编辑器引导式嵌入式烧录助手，规划）**：probe-first（先只读识别/板卡 profile，禁止烧测试镜像猜架构）→ 容量/保护/备份 → 目标确认后自检 → 编译/擦测试区/烧录/校验；未知/容量不足 fail-closed；无硬件可编译；未知架构胖包（裸机需选板卡）；外部二进制仅高级模式、不保证；**post-Gate-E/嵌入式非阻塞轨道**，非 Gate-L/Gate-E must；编辑器只调 flash service；详见语言 19 §4.18、编辑器 26.4.3/22 ED-61/13 §8.1.1。
>
> **本仓归属**：本仓不承接 D94/D95 核心实现；D95 的烧录界面属编辑器嵌入式模式，不并入系统 UI；当前只记录。

> **D93（2026-12-22 用户决定：主线优先 + 1.0 兼容最大化 + 兼容隔离/源码分开放）**：本仓库兼容层源码统一放 `compat/<item>/`（**一个兼容项一个顶层目录**），禁止把厂商/板卡/兼容特判混入核心源码；兼容层必须隔离、可选、非 TCB、可卸载、有支持矩阵与真机证据；主线核心完成后、1.0/BOMB-01 前按 D93 集中做 1.0 兼容批次，不推给 1.x；不改核心语义/不加设备特判；总规则见 `Man语言开发/设计文档/19 §4.16`、`Man语言开发/compat/README.md`。

> **许可证（2026-12-21 用户决定）**：本仓库采用 **MIT + NO CLAUDE License（MITNC-1.0；SPDX `LicenseRef-MITNC-1.0`）**，全文见根目录 `LICENSE`：对除 Anthropic, PBC 及其关联方/代表/爬虫/训练评估管线外的所有人保留 MIT 风格权利，并明确排除 Anthropic。**属 source-available，不是 OSI 开源/FSF 自由软件**；此前文档中“MIT/开源”为历史口径，以 `LICENSE` 为准。

> **2026-12-19 ED-60 默认强调色/深浅模式**：Pure 系统 UI/桌面默认主题主色/基础色 = 白（浅色默认）；支持深色/浅色两套完整主题；默认强调色 = `#8384FF`（与编辑器一致）；主题 token/默认值由系统 UI 规划持有；用户可切换/覆盖；不硬编码进内核/合成器；详见 `Pure系统开发\设计文档\12`、编辑器 22 章 ED-60。

> **📢 2026-12-19 设计文档/规划清单已迁入项目仓**：应用+编辑器 UI 规划在 `Man应用ui库\docs\Man应用ui库-开发规划清单.md`；系统 UI 规划以本仓为准；旧 Desktop 路径、workspace 设计镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

> 你在这个目录里只写 **Man 语言系统 UI 库源码**：`C:\Users\20823\Desktop\pure系统ui库`（GitHub `H-ATK/Man-ui-pure-system`）。
>
> **边界（2026-12-19 用户拆分）**：本仓库 = **Pure 系统 UI 库**（U3/U4、桌面壳/合成器/系统组件）；**应用开发 UI 库另仓**：`H-ATK/Man-ui-application`（本地 `Man应用ui库`）；**嵌入式 UI 库另仓**：`H-ATK/Man-ui-embedded`（本地 `embedded系统ui库`）。本仓库**不是**应用/嵌入式 UI 库；**不得复制/链接应用 UI 或嵌入式 UI 源码**；三仓共享纯 core/包由后续明确约定，当前不假定共用。
>
> **当前阶段**：Gate-L 未过；按 D72，语言未过 Gate-L 不写编辑器/Pure 代码。系统 UI 属 **Pure 阶段/系统侧（U3/U4）**；当前只允许文档/契约/骨架，不写实现；具体启动时点按 Pure Gate-S/P 阶段与用户指示。
>
> **设计依据**：`C:\Users\20823\Desktop\Pure系统开发\设计文档\系统设计路径.md`、`Pure系统开发\设计文档\` 的 UI/系统边界（09/11/12/17/18 等）、`Man语言开发\设计文档\` 17 章 U 轨道与 24 章平台契约、本仓库自己的规划（待建立，不照搬应用 UI 清单）。
>
> **开工第一件事**：读 `Pure系统开发\设计文档\系统设计路径.md`、`C:\Users\20823\Desktop\Man语言开发\规划清单\Man三环Gate清单.md`、`Man语言开发\AGENTS.md`、本仓库 `README.md`；先确认系统 UI 的规划/边界，不要直接按应用 UI 清单开工。

## 🧹 轮末清理测试孤儿进程（强制）

- 每轮结束必须清理本轮测试启动的 `lanc`/`lanc lsp`/`lanc dap`/UI harness/渲染/截图/基准/QEMU/后台脚本等进程；确认无本仓库孤儿；只清自己的，按 PID/命令行核对，禁止无差别按名杀。
- 先查后杀；清不掉就在汇报中写 PID/命令行/原因并阻塞下一轮；规则与语言仓库 `AGENTS.md` 一致。

## 工作区与提交

- 仓库内只放源码/文档/测试/脚本/配置；生成物、日志、临时文件、备份不入库。
- 非项目文件/临时文件：`C:\Users\20823\Desktop\Man本地文件\`；大文件：`Man大文件`。
- GitHub：`https://github.com/H-ATK/Man-ui-pure-system`；本机 SSH 别名 **`gh-man-ui-pure-system`**（不要改回 HTTPS）。
- 只提交本仓库源码/文档；只推 `main`；不打 tag、不 bump 版本；禁止 `git add -A`/`git reset --hard`/`git push --force`；提交前核对 staged 文件。
- 本轮改动只 add 自己拥有的文件；系统 UI 的规划/边界变更需与用户确认，并同步到设计文档/三环/工作区镜像。
- 不写应用 UI 库（`Man-ui-application`）或编译器/Pure 内核源码；缺语言能力登记 OQ/GAP。

## 与其他产品的关系

- **应用开发 UI 库**：`H-ATK/Man-ui-application` → 编辑器/应用消费；本仓库不复制其源码。
- **Pure 系统**：消费本仓库的系统 UI 库（待系统 UI 发布物定型）；Pure 内核/服务源码在 `Pure系统开发`，本仓库不写内核/驱动。
- **语言**：`Man语言开发` 提供语言/平台契约能力；系统 UI 缺口按 OQ/GAP 反馈，不改编译器绕过。
