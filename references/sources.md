# 来源、版本与改编说明

- 原作：**How-Agentic：《从零开始设计智能体》**。
- 作者/维护者：**陈思州（Sizhou Chen）与 Datawhale 社区贡献者**；署名依据 [原仓库 README](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/README.md)。
- 本技能 Contributor / 整理与扩展：[shuaiqitzy](https://github.com/shuaiqitzy)。
- 本技能仓库：[shuaiqitzy/how-agentic-builder](https://github.com/shuaiqitzy/how-agentic-builder)。
- 仓库：[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic)。
- 固定提交：[`7bf76d00290ab9f22a4690215d863f03e4893fc6`](https://github.com/datawhalechina/how-agentic/commit/7bf76d00290ab9f22a4690215d863f03e4893fc6)。
- 整理日期：2026-12-06；通用运行机制与协作流程更新：2026-12-07。
- 阅读范围：中文第 1–10 章的相关机制、章节/实验说明及下列实现抽查。引用定位均固定到上述提交，不依赖 main 后续变化。
- 本次改编将教材内容重组为开发路由、判断准则和验收建议；合并相近主题、删去案例业务细节，补充了面向其他项目的迁移建议。各专题显式区分仓库机制与迁移建议。
- 分步规划、AI 完成实现、用户理解后交接、项目进度与理解反馈按用户要求补充，见 [项目协作流程](project-workflow.md)；它们不作为上游教程原有规范引用。
- 主协调者、开发与学习子智能体的分工、精简交接和版本同步按用户要求补充，见 [开发与学习团队](development-team.md)。它规定本技能的开发协作，不表示目标产品必须采用多 Agent；宿主子智能体边界参考该页链接的官方说明。
- 本技能只指导通用 Agent 构建。教材中的领域应用、训练与具身专题保留来源定位，不提供相应产品能力的实施指南；具体需求写在项目 Prompt 中。
- 不包含全书正文、媒体、模型权重或可直接运行的上游项目。无需联网即可读取本技能的指导；查阅链接、运行上游章节和核对最新 API 需要相应环境。
- 教程实现、历史案例和本技能验证是不同证据。本技能不声称完整复现全书实验，也不保证目标服务当前接口与教学版本相同。

## 使用与许可

上游 README 声明采用 [知识共享署名—非商业性使用—相同方式共享 4.0 国际许可协议（CC BY-NC-SA 4.0）](https://creativecommons.org/licenses/by-nc-sa/4.0/)。本技能的教程改编文档以相同许可提供，保留上述作者、来源、固定版本和改编说明。许可完整条款见[官方许可文本](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode)。

项目中的第三方依赖、素材和被引用实现可能有各自许可，复用时查对应来源；本技能的许可标注不替代对具体复用内容的核对。

## 章节与实现入口

下列“核对”指阅读正文或相应实现/说明；“入口”仅帮助继续查阅，不表示执行过该项目。代码路径与函数名用于定位固定版本，不能视作用户新项目必须采用的接口。

<a id="ch01"></a>

### 第 1 章：行动循环

正文：[第 1 章：行动循环](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part01/chapter01.md)。

正文认识模型、工具、反馈与停止；循环接口另对照第 2 章保留实现。

- [code/chapter01/travel_assistant/main.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter01/travel_assistant/main.py)

<a id="ch02"></a>

### 第 2 章：工具与执行

正文：[第 2 章：工具与执行](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part01/chapter02.md)。

核对循环、登记表、插件组装、版本写入及未知结果回读实验说明。

- [code/chapter02/travel_assistant/loop.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter02/travel_assistant/loop.py)
- [code/chapter02/travel_assistant/registry.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter02/travel_assistant/registry.py)
- [code/chapter02/travel_assistant/harness.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter02/travel_assistant/harness.py)
- [code/chapter02/travel_assistant/plan_tools.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter02/travel_assistant/plan_tools.py)
- [code/chapter02/2-2_result_recovery/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter02/2-2_result_recovery/README.md)

<a id="ch03"></a>

### 第 3 章：上下文

正文：[第 3 章：上下文](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part01/chapter03.md)。

核对 TaskState、Archive、split_turns、ContextBuilder，以及压缩与恢复的验收范围。

- [code/chapter03/travel_assistant/context.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter03/travel_assistant/context.py)
- [code/chapter03/3-2_context_recovery/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter03/3-2_context_recovery/README.md)

<a id="ch04"></a>

### 第 4 章：知识与记忆

正文：[第 4 章：知识与记忆](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part01/chapter04.md)。

核对来源版本和位置、候选融合、范围与时间版本、撤回、新会话实验说明。

- [code/chapter04/travel_assistant/knowledge.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter04/travel_assistant/knowledge.py)
- [code/chapter04/travel_assistant/fusion.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter04/travel_assistant/fusion.py)
- [code/chapter04/travel_assistant/memory.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter04/travel_assistant/memory.py)
- [code/chapter04/4-3_conversation_memory/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter04/4-3_conversation_memory/README.md)

<a id="ch05"></a>

### 第 5 章：长期记忆

正文：[第 5 章：长期记忆](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part02/chapter05.md)。

提炼正文的表示、管理、优化和评价；这些项目/训练文档是深入实现入口，本技能不声称完成其训练复现。

- [code/chapter05/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter05/README.md)
- [code/chapter05/feya/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter05/feya/README.md)
- [code/chapter05/5-5_memory_writer/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter05/5-5_memory_writer/README.md)

<a id="ch06"></a>

### 第 6 章：多智能体

正文：[第 6 章：多智能体](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part02/chapter06.md)。

核对三种组织关系、成员上下文、工具与证据流转及全局调用预算。

- [code/chapter06/shared/member.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter06/shared/member.py)
- [code/chapter06/shared/tool_runtime.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter06/shared/tool_runtime.py)
- [code/chapter06/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter06/README.md)

<a id="ch07"></a>

### 第 7 章：自进化

正文：[第 7 章：自进化](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part02/chapter07.md)。

核对经验/技能/程序三类更新和实验入口；lab_core 是进一步查看候选比较的入口。

- [code/chapter07/7-1_skill_evolution/run.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter07/7-1_skill_evolution/run.py)
- [code/chapter07/7-1_skill_evolution/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter07/7-1_skill_evolution/README.md)
- [code/chapter07/town/lab_core.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter07/town/lab_core.py)

<a id="ch08"></a>

### 第 8 章：Agentic RL

正文：[第 8 章：Agentic RL](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part02/chapter08.md)。

核对正文中的训练、环境、奖励和评价设计，以及章节 README 的运行条件；未执行 GPU 训练。

本节仅保留原教材来源索引，不属于本技能的构建路线。

- [code/chapter08/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter08/README.md)
- [code/chapter08/ENVIRONMENT.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter08/ENVIRONMENT.md)
- [code/chapter08/8-2_returns_environment/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter08/8-2_returns_environment/README.md)

<a id="ch09"></a>

### 第 9 章：具身

正文：[第 9 章：具身](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part02/chapter09.md)。

核对观察/动作接口、示范、动作块、独立检查及章节 README 的仿真与迁移边界；未执行仿真或训练。

本节仅保留原教材来源索引，不属于本技能的构建路线。

- [code/chapter09/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter09/README.md)
- [code/chapter09/ENVIRONMENT.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter09/ENVIRONMENT.md)
- [code/chapter09/9-1_robot_interface/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter09/9-1_robot_interface/README.md)

<a id="ch10"></a>

### 第 10 章：Agent Infra

正文：[第 10 章：Agent Infra](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part02/chapter10.md)。

核对持久任务、恢复状态、事务预算与中断窗口实验说明。

- [code/chapter10/workbench/store.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter10/workbench/store.py)
- [code/chapter10/workbench/budget.py](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter10/workbench/budget.py)
- [code/chapter10/10-2_durable_execution/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter10/10-2_durable_execution/README.md)
- [code/chapter10/workbench/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter10/workbench/README.md)

## 补充工程参考

下列固定快照用于提炼构建决策与故障边界。本技能没有打包、安装或执行这些框架；项目实际复用组件时另记依赖版本、调用接口与验收证据。机制参考不等于当前项目已经具备其能力，也不代表整套架构均适合该项目。

<a id="pi"></a>

### Pi

来源：[earendil-works/pi](https://github.com/earendil-works/pi)，固定提交 [`00ba0b04dd87c8b7b7db5b7c0434d327ff8f9c88`](https://github.com/earendil-works/pi/commit/00ba0b04dd87c8b7b7db5b7c0434d327ff8f9c88)。署名归相应项目作者与贡献者，仓库声明 MIT 许可。

- [agent-core 说明](https://github.com/earendil-works/pi/blob/00ba0b04dd87c8b7b7db5b7c0434d327ff8f9c88/packages/agent/README.md) 与 [循环实现](https://github.com/earendil-works/pi/blob/00ba0b04dd87c8b7b7db5b7c0434d327ff8f9c88/packages/agent/src/agent-loop.ts)：流式事件、工具生命周期、steering 与 follow-up。
- [会话结构](https://github.com/earendil-works/pi/blob/00ba0b04dd87c8b7b7db5b7c0434d327ff8f9c88/packages/coding-agent/docs/sessions.md)、[扩展钩子](https://github.com/earendil-works/pi/blob/00ba0b04dd87c8b7b7db5b7c0434d327ff8f9c88/packages/coding-agent/docs/extensions.md) 与 [SDK](https://github.com/earendil-works/pi/blob/00ba0b04dd87c8b7b7db5b7c0434d327ff8f9c88/packages/coding-agent/src/core/sdk.ts)：会话树、工具调用前后干预和嵌入接口。
- [pi-durable](https://github.com/earendil-works/pi/blob/00ba0b04dd87c8b7b7db5b7c0434d327ff8f9c88/packages/durable/README.md)：提交后可见的状态视图、watch、持久任务、工具意图、显式安全重放与 usage。其状态/存储保证有具体宿主条件；CLI/agent-core 与 durable 分别评估，不能把 durable 的保证算给普通 CLI。

采用的是通用机制说明；没有复制 Pi 的运行核心。实际使用代码或包时保留其许可与第三方声明，核对安装版本，不将引用快照当作最新 API 文档。

<a id="dsh"></a>

### DeepSeek Harness

来源：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)，固定提交 [`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`](https://github.com/deepseek-ai/deepseek-harness/commit/da0d9842537f4ce472691d53ad9467eaa5a0b0a8)。署名归 DeepSeek Harness 作者与贡献者，仓库声明 MIT 许可。

- [架构](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/docs/architecture.md)：能力契约、Provider 组合、Session 日志、模型输入与状态投影。
- [工具管线](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tools/src/pipeline.ts)：执行前控制、真实执行、结果后处理与结构化返回的边界。
- [SSH Provider](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/ssh/README.md)：文件、进程和约束共同绑定远程环境，不能由远程路径推断本地文件。
- [后台任务](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/jobs/README.md)：jobs-local 是进程内、按会话归属的实现；不能直接作为跨服务重启或跨会话外部作业接续的证据。
- [SDK 协议](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/sdk/README.md)：客户端驱动子进程的 stdio JSON-RPC，不等于已实现面向远端客户端的网络服务。

采用的是通用机制与限制说明，不要求复刻其完整插件平台，也没有复制其实现。选用具体 profile/Provider 时检查实际挂载、状态后端、生命周期、许可及权限边界。

## 维护这个技能

需要跟随上游更新或实际使用发现问题时，再做有范围的维护：

1. 记录目标提交，比较受影响章节、实现、调用方及实验说明；保留未变化的规则。
2. 区分稳定机制与 SDK、环境、模型、数值配置等易变内容；接口变化到官方文档和实际安装版本核对。
3. 修改相关专题和本来源索引，不把新案例的单次失败扩大为无条件要求。
4. 检查入口路由和相对链接，运行宿主可用的技能格式校验，再用受影响的真实请求或可控回归检查行为。
5. 报告实际完成的验证；没有执行过的实验继续标为未复现。未经用户要求不自行安排周期更新。

