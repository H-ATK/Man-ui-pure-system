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

