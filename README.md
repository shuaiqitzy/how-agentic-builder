# How-Agentic Builder

一个帮助你边做边学、逐步打造自己 Agent 的 Skill。

**本项目基于 [Datawhale How-Agentic：《从零开始设计智能体》](https://github.com/datawhalechina/how-agentic) 开发。** 原作作者为陈思州（Sizhou Chen）与 Datawhale 社区贡献者；本技能的整理、扩展与维护贡献者为 **[shuaiqitzy](https://github.com/shuaiqitzy)**。

## 它如何帮助你

从你的任务和已有项目出发，先规划开发顺序，再以结对学习的方式推进：

1. 讲清每步的目标、前置条件、交付物和验收方式。
2. 用具体函数、关键代码和运行轨迹解释当前机制。
3. 明确分工：助手处理环境、样板与重复工作，你参与目标取舍、观察和小实践。
4. 每步聚焦一个可观察的变化，提醒相关注意点并检查实际结果。
5. 持续维护一份简洁的 `AGENT_PROJECT.md`，记录当前步骤、待办、学习反馈和关键日志。

实现验收和理解反馈分别记录。你可以说“没懂”来缩小例子，说“继续”进入下一步，或说“这步你来做”让助手代做当前步骤。已有代码和技术选择会被沿用。

## 技术范围

- 模型调用、行动循环、工具接口、执行校验、MCP 与 Skills。
- 多轮状态、上下文预算、压缩与原文回读。
- 有来源的检索回答、跨会话记忆、修订与撤回。
- 按需选择多智能体、自进化、持久运行与预算控制。
- 涉及训练或机器人时，再阅读 Agentic RL 与具身专题。

不要求每个项目都使用全部模块；从能完成当前任务的最小实现开始。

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
使用 $how-agentic-builder，带我边做边学地打造一个科研资料助手。
先了解我的目标和已有代码，规划分步路线并建立项目进度文档。
每次聚焦一步，解释顺序、关键代码和注意点，给我一个小实践。
```

继续已有项目时：

```text
使用 $how-agentic-builder，先读项目的 AGENT_PROJECT.md，
核对实际进度，再带我推进下一步。
```

## 文件入口

- [SKILL.md](SKILL.md)：技能入口和结对学习规则。
- [项目协作流程](references/project-workflow.md)：开发顺序、实践交接和记录方法。
- [项目进度模板](assets/agent-project.md)：在目标项目中填写的进度文档。
- [来源索引](references/sources.md)：固定版本的章节和代码入口。
- [贡献者](CONTRIBUTORS.md)：本技能贡献者与上游致谢。

## 来源与改编

知识来源固定到 How-Agentic 提交 [`7bf76d00290ab9f22a4690215d863f03e4893fc6`](https://github.com/datawhalechina/how-agentic/commit/7bf76d00290ab9f22a4690215d863f03e4893fc6)。

本技能将教程重组为开发决策、按需参考与验收建议，并补充结对学习节奏、项目进度模板及实践反馈规则。各参考区分原仓库机制和迁移建议，详细说明见 [sources.md](references/sources.md)。

仓库发布技能文档与模板。已进行格式、链接检查以及隔离的离线场景试用；这不等于完整复现全书实验，也不保证任意真实模型或目标项目的表现。技能本身不会提供模型凭据、工具权限或训练资源。

## 许可

教程改编文档沿用上游的 **CC BY-NC-SA 4.0（署名—非商业性使用—相同方式共享）**。完整条款见 [LICENSE](LICENSE)，署名与改编说明见 [来源索引](references/sources.md)。第三方依赖和素材按各自许可处理。
