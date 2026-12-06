# 来源、版本与改编说明

- 原作：**How-Agentic：《从零开始设计智能体》**。
- 作者/维护者：**陈思州（Sizhou Chen）与 Datawhale 社区贡献者**；署名依据 [原仓库 README](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/README.md)。
- 本技能 Contributor / 整理与扩展：[shuaiqitzy](https://github.com/shuaiqitzy)。
- 本技能仓库：[shuaiqitzy/how-agentic-builder](https://github.com/shuaiqitzy/how-agentic-builder)。
- 仓库：[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic)。
- 固定提交：[`7bf76d00290ab9f22a4690215d863f03e4893fc6`](https://github.com/datawhalechina/how-agentic/commit/7bf76d00290ab9f22a4690215d863f03e4893fc6)。
- 整理日期：2026-12-06。
- 阅读范围：中文第 1–10 章的相关机制、章节/实验说明及下列实现抽查。引用定位均固定到上述提交，不依赖 main 后续变化。
- 本次改编将教材内容重组为开发路由、判断准则和验收建议；合并相近主题、删去案例业务细节，补充了面向其他项目的迁移建议。各专题显式区分仓库机制与迁移建议。
- 分步规划、边做边学、项目进度文档和实践反馈的协作流程按用户要求补充，见 [项目协作流程](project-workflow.md)；它不作为上游教程原有规范引用。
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

- [code/chapter08/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter08/README.md)
- [code/chapter08/ENVIRONMENT.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter08/ENVIRONMENT.md)
- [code/chapter08/8-2_returns_environment/README.md](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/code/chapter08/8-2_returns_environment/README.md)

<a id="ch09"></a>

### 第 9 章：具身

正文：[第 9 章：具身](https://github.com/datawhalechina/how-agentic/blob/7bf76d00290ab9f22a4690215d863f03e4893fc6/docs/zh/part02/chapter09.md)。

核对观察/动作接口、示范、动作块、独立检查及章节 README 的仿真与迁移边界；未执行仿真或训练。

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

## 维护这个技能

需要跟随上游更新或实际使用发现问题时，再做有范围的维护：

1. 记录目标提交，比较受影响章节、实现、调用方及实验说明；保留未变化的规则。
2. 区分稳定机制与 SDK、环境、模型、数值配置等易变内容；接口变化到官方文档和实际安装版本核对。
3. 修改相关专题和本来源索引，不把新案例的单次失败扩大为无条件要求。
4. 检查入口路由和相对链接，运行宿主可用的技能格式校验，再用受影响的真实请求或可控回归检查行为。
5. 报告实际完成的验证；没有执行过的实验继续标为未复现。未经用户要求不自行安排周期更新。

