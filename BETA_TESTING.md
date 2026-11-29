# NeuroLife v0.1.0-beta.1 — 公开测试注意事项

> **测试候选版 / 不适合用于已有生产数据。** 本文件描述目前掌握的测试证据与已知风险，不代表完整安全验收或法律授权结论。本文档更新于 2026-11-29。

## 适用人群

适合熟悉 Windows、DeepSeek Harness（DSH）及其 Profile 的自愿测试者。**首次安装请创建独立 DSH Profile、使用空白 Persona 和独立数据库。** 不要直接覆盖现有 AI 角色或已有长期记忆。

## 已经有的验证证据

- 发布候选的 ZIP 文件清单/哈希、基本静态语法与部分模拟回归测试通过。
- Windows 独立环境中，真实 DSH CLI 可以将插件注册到测试 Profile，`--dump-config` 能查看静态注册结果。
- 独立 SQLite 写入及 BM25 关键词检索通过。
- 本地 BGE ONNX 服务在隔离端口完成真实 512 维向量推理和 SQLite 语义召回。
- 原环境有部分 RamKo Owner 审阅与认知页面测试结果。

**以上不是新版 ZIP 的全链路运行验收。**

## 本 Beta 已知限制与风险

| 项目 | 现状 |
| --- | --- |
| 完整自动安装 | 从一个 MD 自动下载并完成空白 DSH_HOME 首装、注册及启动的流程尚未通过 |
| 新版真实 DSH Host | 尚无完整的新包运行日志与加载/卸载证据；静态 CLI 注册不能替代 |
| 上游及第三方授权 | Fish Soul 版权通知、部分自有/移植源码及潜在 AGPL 组件的再分发适用性仍待确认 |
| QQ / Owner 权限 | Guard、真实子代理与恢复过程的权限隔离仍需宿主证据；未验证高风险通道应保持关闭 |
| NextGen P1/P6 | 反馈作用域、重复证据和关闭后历史效果仍有审计发现；候选修复补丁不等于已合并 |
| 向量模型安装 | 不包含可验证、可自动获取的 BGE 权重与 tokenizer 完整流水线；基础 BM25 不依赖 Embedding |
| 数据升级/回滚 | 未完成对既有生产角色和旧数据库的完整验证；不可覆盖旧记忆 |
| QQ、语音、桌面、Live2D | 按需安装的外部服务；没有默认可用或完整兼容保证 |

## 测试前请确认

- Windows 10/11 x64、兼容的 DSH Desktop/CLI 与支持 `node:sqlite` 的 Node 24+。
- 自己配置的模型 Provider / API 凭据；ZIP 不包含模型额度或个人 Token。
- 只使用全新 Profile；不要拿正式数据库做实验。
- 最小权限：QQ 主动外发、外部工具执行、GoalAction、麦克风、桌面音频和持续屏幕采集保持关闭，除非功能已单独授权并通过相关安全检查。
- 拿到 ZIP 后先使用同一 Release 的 `.sha256` 文件校验；若来源不可信，停止安装。

## 安装入口

[DSH Agent 安装说明](INSTALL_NEUROLIFE_WITH_DSH.md) · [用户手册](NEUROLIFE_USER_GUIDE.md) · [功能介绍](NEUROLIFE_PLUGIN_INTRO.md)

请把 DSH 安装说明当作**指导 Agent 执行预检的任务文本**，并不意味着它已经能完全无人值守安装。真正使用前应核对 Release 文件名、当前 DSH 命令和实际包内脚本。

## 如何反馈

请在 [GitHub Issues](https://github.com/rimho721-maker/NeuroLife/issues) 描述非敏感问题，并包含：DSH 版本、Windows/Node 版本、所用包的 SHA256、独立 Profile 的复现步骤及**已脱敏**的错误日志。

**不要把 API Key、QQ Token、个人 Persona、聊天记录、数据库或包含身份的日志发到公开 Issue。** 涉及可能泄漏凭据、越权或恶意调用的报告，请使用私下渠道向维护者披露，避免公开复现细节。

## 许可与发布约束

本项目派生自 [dsh-fish-soul](https://github.com/Britneycode/dsh-fish-soul)，并与其他第三方组件集成。某一上游项目的 `package.json` 声明 MIT，不代表混合来源的整个发行包自动属于 MIT。See-Now 独立插件目前采用 Apache-2.0，KIRA 上游采用 AGPL-3.0；需要依据**实际复制进发布包的源码及对应版本**处理授权、版权和源代码提供义务。

本文仅公开现有审查情况，**不能代替缺失的第三方分发权利确认**。
