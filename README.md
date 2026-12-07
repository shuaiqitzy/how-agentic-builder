# How-Agentic Builder

一个帮助你边做边学、逐步打造自己 Agent 的 Skill。

**本项目基于 [Datawhale How-Agentic：《从零开始设计智能体》](https://github.com/datawhalechina/how-agentic) 开发。** 原作作者为陈思州（Sizhou Chen）与 Datawhale 社区贡献者；本技能的整理、扩展与维护贡献者为 **[shuaiqitzy](https://github.com/shuaiqitzy)**。

## 它如何帮助你

从你的任务和已有项目出发，先规划开发顺序，再以结对学习的方式推进：

1. 讲清每步的目标、前置条件、交付物和验收方式。
2. 用具体函数、关键代码和运行轨迹解释当前机制。
3. AI 完成当前模块的代码、配置、检查与排错，你通过讨论、查看代码和观察运行学习；小练习可选。
4. 每步聚焦一个可观察的变化，提醒相关注意点并检查实际结果。
5. 持续维护一份简洁的 `AGENT_PROJECT.md`，记录当前步骤、待办、学习反馈和关键日志。

实现验收和理解反馈分别记录。模块演示和答疑后，等你明确表示理解并可以继续，再进入下一模块；不设考试，也不从测试通过推断理解。你可以说“没懂”来缩小例子，或明确授权连续推进某个范围。已有代码和技术选择会被沿用。

宿主支持子智能体时，主会话负责协调和记录，开发子智能体完成实现，学习子智能体读取实际代码与运行证据后辅助理解。按阶段派发、定向续接，默认不复制完整聊天；审查和资料调研按需增加。开发团队与目标产品架构分开，不因此要求你的 Agent 产品也采用多智能体。

只读角色不自动拥有独立权限沙盒。没有原生委派工具时如实由单体承担相同交接流程；技能本身不安装运行平台或改写宿主配置。

## 技术范围

- 模型调用、行动循环、工具接口、执行校验、MCP 与 Skills。
- 流式事件、运行中输入、共享状态、上下文重建与会话分支。
- 持久任务、后台作业、重连核对、本地/远程执行与部署边界。
- 外部资料与持久状态的接入契约，按需使用的多 Agent 运行协调。
- 调用用量、资源指标的归属、未知值、重试与预算控制。

只指导 Agent 本身的构建。领域流程、专用能力和产品页面由各项目 Prompt 指定，不写成技能的必做模块。不要求每个项目使用全部机制，也不预先绑定某个底座；启动项目时按实际环境比较成熟组件和轻量核心。

## 本地安装

需要 Git 和支持本地 Skills 的宿主。以 Codex 的技能目录为例，在目标目录尚不存在时运行：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/shuaiqitzy/how-agentic-builder.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/how-agentic-builder"
```

若已存在同名目录，先核对现有版本再更新。其他宿主可按各自规则加载 `SKILL.md` 及相邻参考文件。

## 使用示例

```text
使用 $how-agentic-builder，帮我构建一个能读取项目文件并调用工具的 Agent。
先了解我的目标和已有代码，规划分步路线并建立项目进度文档。
每次由你完成一个模块，解释顺序、关键代码和注意点，演示真实运行。
支持子智能体时，请分别委派开发与学习任务，由主会话向我交接。
等我明确理解且可以继续后再进入下一模块。
```

继续已有项目时：

```text
使用 $how-agentic-builder，先读项目的 AGENT_PROJECT.md，
核对实际进度，再带我推进下一步。
```

## 文件入口

- [SKILL.md](SKILL.md)：技能入口和结对学习规则。
- [项目协作流程](references/project-workflow.md)：开发顺序、理解交接和记录方法。
- [开发与学习团队](references/development-team.md)：角色、精简任务包、实际成果交接和版本同步。
- [架构与底座选型](references/architecture.md)：职责、数据关系、组件选择及复用边界。
- [项目进度模板](assets/agent-project.md)：在目标项目中填写的进度文档。
- [来源索引](references/sources.md)：固定版本的章节和代码入口。
- [贡献者](CONTRIBUTORS.md)：本技能贡献者与上游致谢。

## 来源与改编

知识来源固定到 How-Agentic 提交 [`7bf76d00290ab9f22a4690215d863f03e4893fc6`](https://github.com/datawhalechina/how-agentic/commit/7bf76d00290ab9f22a4690215d863f03e4893fc6)。

本技能将教程重组为开发决策、按需参考与验收建议，并补充结对学习节奏、项目进度模板及理解反馈规则。还参考 [Pi](https://github.com/earendil-works/pi) 与 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的事件、状态、执行与恢复机制。来源索引分别记录固定版本、参考范围与实际复用组件的区别；这不表示已安装这些底座，详见 [sources.md](references/sources.md)。

仓库发布技能文档与模板。已进行格式、链接检查以及隔离的离线场景试用；这不等于完整复现全书实验，也不保证任意真实模型或目标项目的表现。技能本身不会提供模型凭据、工具权限或训练资源。

## 许可

教程改编文档沿用上游的 **CC BY-NC-SA 4.0（署名—非商业性使用—相同方式共享）**。完整条款见 [LICENSE](LICENSE)，署名与改编说明见 [来源索引](references/sources.md)。第三方依赖和素材按各自许可处理。
