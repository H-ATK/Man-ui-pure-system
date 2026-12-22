# Man-ui-pure-system

> **2026-12-19 默认强调色/深浅模式（ED-60 修订）**：Pure 系统 UI/桌面默认主题**主色/基础色 = 白（浅色默认）**；**支持深色/浅色两套完整主题**；默认强调色 = **`#8384FF`**（与编辑器一致）；用户可切换/覆盖；不硬编码进内核/合成器；亮色下强调色仅填充/边框/图标/强调（对比度见 Pure 12、编辑器 07/23）。

> **📢 2026-12-19 设计文档/规划清单已迁入项目仓**：应用+编辑器 UI 规划在 `Man应用ui库\docs\Man应用ui库-开发规划清单.md`；系统 UI 规划以本仓为准；旧 Desktop 路径、workspace 设计镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

Man 语言的**系统 UI 库**（Pure 系统 UI；U3/U4、桌面壳/合成器/系统组件）。

- **应用开发 UI 库**：`H-ATK/Man-ui-application`（本地 `C:\Users\20823\Desktop\Man应用ui库`）；
- **嵌入式 UI 库**：`H-ATK/Man-ui-embedded`（本地 `C:\Users\20823\Desktop\embedded系统ui库`，2026-12-19 建）；
- **本仓库**：系统 UI 库；本地 `C:\Users\20823\Desktop\pure系统ui库`（已初始化；GitHub `H-ATK/Man-ui-pure-system`）；
- 应用/系统/嵌入式 UI **三仓**独立维护，不互相复制源码；共享纯 core 边界待系统 UI 规划确定（`Man-ui-core` 未建、按需）；
- 开工规则见本仓库 `AGENTS.md`；系统 UI 的具体规划/启动时点待建立与确认，当前不写实现。

## 许可证

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

本项目采用 **MIT + NO CLAUDE License（MITNC-1.0）**：对除 **Anthropic, PBC** 及其关联方、代表、爬虫、训练/评估管线和模型之外的任何人，保留 MIT 风格的使用、修改、分发、再许可和销售权利；对 Anthropic 明确排除，并保留文本与数据挖掘权利（含 EU DSM Directive Art. 4(3)）。

- 许可证全文：[`LICENSE`](LICENSE)
- SPDX 标识：`LicenseRef-MITNC-1.0`
- **性质：source-available，不是 OSI 开源许可证，也不是 FSF 自由软件；GitHub 会显示为 `Other` / custom。**
- 官方许可证来源：[the-shop/mitnc](https://github.com/the-shop/mitnc)

## D98/D99 库包与验证（2026-12-22 用户批准；规划）

- 系统 UI 库（本仓）最终发布物 = **单文件 `.manpkg`**（kind=ui-system，`supported_modes` 为 ISO/Pure；源码/IR + 可选目标静态对象 + manifest/签名/SBOM）；**不是文件夹、不是 `.so`**；静态链接进系统 UI/ISO；不混入应用/嵌入式 UI。
- 源码仓不提交 `.manpkg`/构建产物/解包目录；`.manpkg` 发 Releases/registry；开发期 `dev-latest`（D52 不打 tag），正式后 semver；当前只有 README/设计，无实现/包。
- 消费：ISO/Pure 项目依赖页选择并验证；D97 过滤；`mans.lock` 固定；静态链接；不加载 `.so`；不复制源码。
- 验证（D99）：签名/哈希/整包内容（所有模块/依赖/预编译对象，不只样例/被调用函数）/符号/ABI/target/模式/禁用 API/宿主 libc/CRT/动态库；编辑器只是前端，包管理器/编译器/链接器/CI 同规则；跑测试仅补充；失败 fail-closed；当前未实现、不宣称已防护。
- D98/D99 不是 Gate-L/Gate-E must、不新开 Gate；按 GAP-09/11/12/22、GL-08、D97 与 Gate-S 后阶段落地；详见语言 19 §4.21/§4.22、编辑器 26.11。
