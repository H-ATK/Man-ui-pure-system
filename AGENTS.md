# AGENTS.md — Man-ui-pure-system（系统 UI 库）

> ⏸️ **2026-12-23 16:50 HOLD（用户）：先整理所有计划清单与给 AI 的文档，各 AI 先只读核对清单；清单未改完，先不要开始干活。** 本仓本轮只读核对，不实现/不提交/不抢锁；等 Man 主仓 `HOLD.md`/`规划清单/Man计划总览-2026-12-23.md` 与 Lead 通知；服务器线已删（D108）、聚焦嵌入式+独立生态（D109）、Xtensa Tier3 规划；Gate-L NOT PASSED、1.0 未完成、无发布、P0 不 waiver、L2。


> 许可证：**MITNC-1.0（MIT + NO CLAUDE，SPDX `LicenseRef-MITNC-1.0`）**，见根目录 `LICENSE`；source-available，非 OSI 开源；排除 Anthropic。
> **共享规则看 `Man语言开发/AGENTS.md`；决策看 `Man语言开发/设计文档/19`；当前状态看 `Man语言开发/HANDOFF.md`。本文件只写本仓职责/边界/专属规则，不重复全局 D 通知。**
> **D103（2026-12-22）**：1.0 完整交付 = Gate-L + 全部设计清单项；无排除项；主线先、其他后；BOMB-01 既有清单不变；硬平台边界保留。**Android 相关设计/清单已删除，不得恢复 Android target/JNI/NDK/`.so`/`cdylib`。**
> **通用纪律**：只写本仓；共享文件/提交前抢 `C:\Users\20823\Desktop\Man本地文件\ai-write.lock`；只 add 自己的文件，不 `git add -A`，不提交他人 WIP；不 force/reset/clean；只推 `main`；不打 tag/不 bump 版本；轮末只清自己启动的进程/孤儿（按 PID/命令行，不全局按名杀）；Gate 未过只写设计/契约，不写实现。

## 本仓职责
- Pure 系统 UI 库（U3/U4、桌面壳/合成器/系统组件）；规划/契约阶段。
- **阶段**：Gate-S 后 / P1–P4；当前只有 README/设计，无实现/包；Gate-L/E 未过不写实现。

## 硬规则
1. `kind=ui-system`，`supported_modes` 仅 ISO/Pure；系统 UI 属本仓；桌面壳/合成器/系统组件；服务器控制面/嵌入式 UI 不并入。
2. D103：完整 U5（无障碍）等原后置项纳入 1.0、阶段后置；不改变“系统 UI 在 Gate-S 后”的阶段顺序；BOMB 既有清单不变。
3. 发布：D98 单文件 `.manpkg`（静态链接系统 UI/ISO；不是 `.so`/文件夹；源码仓不存产物）；D99 全量验证/模式强制；当前无实现/包。
4. 不写应用/编辑器 UI、嵌入式 UI、驱动/内核/编译器；不复制其它 UI 仓源码。
5. GitHub `H-ATK/Man-ui-pure-system`；只写本仓；Android 相关设计已删除。

## 开工前
- 读 `Man语言开发/AGENTS.md`、`HANDOFF.md`、本仓 README/规划；确认当前阶段与边界；只写本仓。

