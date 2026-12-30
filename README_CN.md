# Awesome Robot-Use Agent

<p align="center">
  <img src="assets/overview.svg" width="100%" alt="VLM 通过 harness 和可选工具模型控制机器人；机器人交互经验用于模型后训练。">
</p>

<p align="center"><strong>用视觉语言模型作为智能体控制机器人</strong></p>

本项目关注一类**机器人使用智能体（Robot-Use Agent，RUA）**：由**视觉语言模型（VLM）决定机器人如何行动**。例如，夹爪闭合后，模型可以查看腕部相机画面，决定抬起物体还是换个位置重新抓取。我们也收录开发阶段的主控方式：模型根据执行时的视觉反馈编写、测试和修正机器人程序，随后将程序部署到机器人上。

VLM 可以给出位姿或运动原语、编写代码，也可以把具体步骤交给 VLA 策略、世界动作模型、感知模型或运动规划器。两张方法表分别关注连接模型决策与机器人执行的 **Harness**，以及利用机器人经验改进决策模型的**后训练**。后续章节整理智能体评测基准，以及用于训练或评测的环境合成方法。

欢迎贡献和推荐论文！

**最近整理：** 2026-12-30 · **收录范围：** 178 项独立控制／后训练工作／项目 · [English](README.md)

- [范围与分类](#-范围与分类)
- [Harnesses](#-harnesses)
- [后训练](#-后训练)
- [基准与评测](#-基准与评测)
- [环境合成](#-环境合成)

---

## 🧭 范围与分类

| 类别 | 主要问题 | 典型贡献 |
|---|---|---|
| **Harnesses** | 如何让 VLM 有效观察、操作和恢复失败？ | 机器人 API、代码执行、工具编排、反馈、记忆、上下文演示、程序与技能改进 |
| **后训练** | 如何通过机器人经验优化承担决策的 VLM 参数？ | 监督微调（SFT）、蒸馏、强化学习（RL）及其组合 |

这两个类别**可以重叠**：同时有两类贡献的工作会出现在两张表中。Harness 不一定无需训练。仅更新记忆或技能程序不属于模型后训练；仅训练下游工具也不满足后训练类别的条件。

**收录：** VLM 根据视觉输入主导机器人动作、工具调用、计划／约束合成，或基于执行反馈进行程序开发与修复。明确区分在线控制与开发阶段主控；程序随后独立运行并不取消其 harness 收录资格。

**不纳入主列表：** 不涉及 VLM 主导机器人控制的独立视觉问答、空间理解、奖励建模或数据标注；没有 VLM 主导决策循环的常规端到端 VLA/WAM 策略；独立电脑／GUI 任务与游戏。

本列表是精选汇总，并非穷尽文献的系统综述或跨论文排行榜。

**整理说明：** 日期原则上为首次公开月份；同一工作的版本、更名和训练配置合并计数。机器人经视觉界面操控仍在范围内。训练数据、权重、代码和完整复现状态分别判断。见 [本轮检索与收录记录](docs/updates/2026-12-30.md)。

---

## 📚 精选论文

### 🔹 Harnesses

| 论文／项目 | 来源 | 日期 | Harness 贡献／执行工具 | 资源 |
|---|---|---|---|---|
| [**ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents**](https://arxiv.org/abs/2612.45193) | arXiv / 项目 | 2026-12 | 正式论文系统比较三维感知、代码／工具动作抽象与主模型能力；视觉智能体组合短程序并从执行反馈恢复，无任务专用训练。2026-10 项目预览，2026-12 正式论文。 | [GitHub](https://github.com/fast-rua/ORA) · [文档](https://fastrua.ai/ora/docs/) |
| [**η₀-RL Towards General Embodied Intelligence**](https://arxiv.org/abs/2612.45317) | arXiv | 2026-12 | 多模态编程智能体通过观测、控制代码及物理反馈修复行为，可在不同编程 harness 中运行；仿真 RL 更新主控模型，无需人工演示。 | [论文](https://arxiv.org/abs/2612.45317) |
| [**PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents**](https://arxiv.org/abs/2612.45377) | arXiv | 2026-12 | 2B VLM 根据相机图像编写包含二维目标与三维偏移的 Python 单元，由标定几何和九个原语执行并返回反馈；部署不依赖检测器或 VLA。 | [论文](https://arxiv.org/abs/2612.45377) |
| [**RUA-RSI: Robot-Use Agents That Build Worlds to Recursively Improve Themselves**](https://arxiv.org/abs/2612.43061) | arXiv | 2026-12 | 视觉编程智能体从初始图像构建物理仿真，在扰动场景中预演，并将步骤、检查和修复写入经验手册，供新的真机智能体使用；更新 harness 而非模型权重。 | [论文](https://arxiv.org/abs/2612.43061) |
| [**CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object**](https://arxiv.org/abs/2612.42946) | arXiv | 2026-12 | 冻结 VLM 通过腕部相机规划、引导夹爪并检查进展，确定性逆运动学与物体交互回放负责执行；每种物体需要一次演示。 | [论文](https://arxiv.org/abs/2612.42946) · [GitHub](https://github.com/sunnyraj10411/CRANE) |
| [**DexHarness: Harness Learning for Dexterous Manipulation**](https://arxiv.org/abs/2612.42300) | arXiv | 2026-12 | 冻结前沿模型控制灵巧操作，编程智能体通过共享预训练和任务适配改进指令、工具与技能库；这里的 harness 学习更新产物，不更新 VLM 权重。 | [论文](https://arxiv.org/abs/2612.42300) · [项目](https://krafton.ai/blog/dexharness/) |
| [**RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents**](https://arxiv.org/abs/2612.41437) | arXiv | 2026-12 | 视觉智能体通过共享三维几何与动作分块接口跨异构仿真器探索，异步基础设施和 DAGPO 在无教师演示条件下训练主控 VLM。 | [论文](https://arxiv.org/abs/2612.41437) · [GitHub](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1) |
| [**Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback**](https://arxiv.org/abs/2612.40783) | arXiv | 2026-12 | 视觉执行智能体使用结构化黑板，事后复盘协同演化策略经验与验证后的感知代码；修改记忆和可执行工具，模型参数固定。 | [论文](https://arxiv.org/abs/2612.40783) |
| [**LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1**](https://arxiv.org/abs/2612.40549) | arXiv | 2026-12 | 开发阶段通过仿真观测与验证迭代双机器人穿衣程序，在模型权重固定时改进工具与记忆；需区分提交的程序和在线 VLM 控制。 | [论文](https://arxiv.org/abs/2612.40549) |
| [**Coding Agents as Task Compilers: From Specifications to State-Centric Visual Control Specialists (SCTC)**](https://arxiv.org/abs/2612.40577) | arXiv | 2026-12 | 开发阶段视觉任务编译生成可独立执行的状态记忆、编码器与控制器模块；仅收录基于 RGB 的物体推动实验，游戏结果不计入本列表。 | [论文](https://arxiv.org/abs/2612.40577) |
| [**Auriga-Atom: Hierarchical Composition of Deliberative Planners and Action Models for Bimanual Manipulation**](https://arxiv.org/abs/2612.40608) | arXiv | 2026-12 | 在 Auriga 上组合冻结推理与动作模型，加入视觉审查、分期结构记忆、置信度门控和轨迹边界修正；智能体决策位于动作模型工具之上。 | [论文](https://arxiv.org/abs/2612.40608) · [GitHub](https://github.com/StellarEdge-AI/Auriga-Atom) |
| [**GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents**](https://arxiv.org/abs/2612.41331) | arXiv | 2026-12 | 冻结视觉智能体通过局部可达性检查、运动偏差诊断和既有进度检查完成长程移动操作；确定性计算依赖机载观测而非仿真真值。 | [论文](https://arxiv.org/abs/2612.41331) |
| [**STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model**](https://arxiv.org/abs/2612.40330) | arXiv | 2026-12 | 冻结视觉智能体根据 RGB、机器人位姿误差及每类部件一次演示改进空间笔记与拆解代码技能，冻结技能用于未见主板。 | [论文](https://arxiv.org/abs/2612.40330) |
| [**When Should Robot-Use Agents Forget?**](https://arxiv.org/abs/2612.41181) | arXiv | 2026-12 | 从相同抓取后状态比较保留与清空对话；Anchor Preemption 以冻结视觉监控触发停止和上下文清除。另训练动态场景 4B-RL 基线，需与无需再训练的抢占组件区分。 | [论文](https://arxiv.org/abs/2612.41181) |
| [**ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies**](https://arxiv.org/abs/2612.41434) | arXiv | 2026-12 | ProDigi 在获知任务前编写并测试感知与运动工具，再依据视觉和关节反馈规划双手灵巧机器人运动；包含 RoboLab-Dex 和真机实验。 | [论文](https://arxiv.org/abs/2612.41434) · [GitHub](https://github.com/Proception-AI/pro-digi) |
| [**WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model**](https://arxiv.org/abs/2612.38306) | arXiv | 2026-12 | 视觉编程智能体维护持久场景模型，先预演程序，仅在无法确认下一步时请求新视角；建模精度围绕下一次接触需求分配。 | [论文](https://arxiv.org/abs/2612.38306) · [项目](https://wuro-ai.github.io/WorldRUA/) |
| [**The Harness: One Agent Harness for Anything that Acts**](https://arxiv.org/abs/2612.39739) | arXiv | 2026-12 | 视觉智能体编写带保护的感知控制程序，将学习策略作为有限时技能调用，局部反射在模型决策间执行；仅收录机器人操作配置。 | [论文](https://arxiv.org/abs/2612.39739) · [GitHub](https://github.com/EvolvingLMMs-Lab/the-harness) |
| [**What Makes a Good Harness for Robot-Use Agents? (Robo-Pi)**](https://arxiv.org/abs/2612.38661) | arXiv | 2026-12 | Robo-Pi 在持久 Python 中执行视觉智能体代码，支持并发传感器反馈控制、动作前几何检查及策略工具；研究哪些工具可由模型自行编程替代。 | [论文](https://arxiv.org/abs/2612.38661) |
| [**LongRua-Mech: Agency Above, Accountability Below for Compositional Robot-Use Agents**](https://arxiv.org/abs/2612.36158) | arXiv | 2026-12 | 视觉编程智能体在确定性证据、持物状态和接触控制层之上组合回合内运动；RoboDojo 结果为本地 Agent Track 评测，非已确认官方榜单成绩。 | [论文](https://arxiv.org/abs/2612.36158) · [GitHub](https://github.com/LongShine-AI-Research/LongRua-Mech) |
| [**Agentic Robotic Ultrasound with an LLM Coding Agent**](https://arxiv.org/abs/2612.37225) | arXiv | 2026-12 | 编程智能体编写感知、标定和力控程序，读取超声图像选择探头运动；证据来自 15 次体模试验，不是患者临床部署。 | [论文](https://arxiv.org/abs/2612.37225) |
| [**VSAP: Visual Servoing as Policies -- Agentic Design for Real-Time Manipulation**](https://arxiv.org/abs/2612.36946) | arXiv | 2026-12 | 开发阶段 VLM 在数字孪生中选择和测试视觉特征、参考与阶段逻辑，编译为固定 MPC 执行的任务规格；部署时无需在线 VLM 调用。 | [论文](https://arxiv.org/abs/2612.36946) |
| [**ForceDuplex: Full-Duplex Force-Aware Robot Agents that Listen, Feel and Revise While Acting**](https://arxiv.org/abs/2612.36391) | arXiv | 2026-12 | 流式 VLM 根据语言、视觉与力反馈修订可撤销目标，由局部接触控制器执行；训练的动作选择指针是辅助组件，不代表 VLM 后训练。 | [论文](https://arxiv.org/abs/2612.36391) |
| [**Linker-DREAM: Drafted Reference keyframes for Embodied Action Mapping**](https://arxiv.org/abs/2612.37123) | arXiv | 2026-12 | 机器人使用智能体选择生成的接触关键帧，并在标定三维场景中搜索可行臂手动作块；生成图像提供接触先验而非真实几何，原名 Linker-IRIS。 | [论文](https://arxiv.org/abs/2612.37123) |
| [**TempoPlan: Programmatic Task Planning with Online Scene Adaptation for Laboratory Robotics**](https://arxiv.org/abs/2612.36513) | arXiv | 2026-12 | 开发阶段根据仿真和视觉检查修订机器人程序，冻结首个验证成功的解，再由低成本智能体根据实时观测定位模块参数，评测留出实验室任务。 | [论文](https://arxiv.org/abs/2612.36513) · [GitHub](https://github.com/hbhuiyou/TempoPlan) |
| [**HomeBody: A Humanoid That Explores, Remembers, and Acts on Its Own**](https://arxiv.org/abs/2612.36163) | arXiv | 2026-12 | 前沿 VLM 利用自主探索所得场景重建和视觉语义记忆选择人形机器人技能，根据执行反馈修订未见真实任务的计划。 | [论文](https://arxiv.org/abs/2612.36163) · [GitHub](https://github.com/Stanford-TML/homebody) |
| [**TouchICL: Efficient and Evolving Tactile In-Context Learning for Contact-Rich Robot Manipulation**](https://arxiv.org/abs/2612.37035) | arXiv | 2026-12 | 冻结视触觉 VLM 利用接触对齐演示和自适应动作粒度决策，高速触觉监控中断异常，可复用触觉技能支持探测和恢复。 | [论文](https://arxiv.org/abs/2612.37035) |
| [**HoloAgent-1 Technical Report**](https://arxiv.org/abs/2612.35204) | arXiv | 2026-12 | 视觉智能体利用观测、执行反馈和共享记忆推进、恢复或重规划导航与操作，并协调异构机器人；离线 RSI 修改 harness，v1 代码计划于 2027 年 1 月发布。 | [论文](https://arxiv.org/abs/2612.35204) · [项目](https://github.com/HorizonRobotics/HoloAgent) |
| [**DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation**](https://arxiv.org/abs/2612.35449) | arXiv | 2026-12 | 智能体配置通过多模态提示和评判器连接高层 VLM 与灵巧 WLA，处理打断与恢复；DexWLA 的大规模动作模型训练属于下游工具训练。 | [论文](https://arxiv.org/abs/2612.35449) |
| [**Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration**](https://arxiv.org/abs/2612.35284) | arXiv | 2026-12 | 开发阶段分析一次遥操作演示，单独练习缺失技能并改进可调用代码与参数；部署智能体使用这些工具，当前证据限于初步桌面旋转实验。 | [论文](https://arxiv.org/abs/2612.35284) |
| [**LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents**](https://arxiv.org/abs/2612.34811) | arXiv | 2026-12 | 冻结视觉规划器结合异步遥测监控器和可中断控制器，应对扰动恢复与目标切换；监控器 LoRA 训练与规划器后训练分开。 | [论文](https://arxiv.org/abs/2612.34811) · [GitHub](https://github.com/boss-server-ops/LiveRUA) |
| [**A Recursive Self-Improving Harness for Training-Free Generalist Navigation (RING-Nav)**](https://arxiv.org/abs/2612.34244) | arXiv | 2026-12 | RING-Nav 让冻结 VLM 根据任务进度、空间证据和反馈编排导航工具，经验图跨回合保留有效工具转移，不更新权重。 | [论文](https://arxiv.org/abs/2612.34244) |
| [**Scaling by Structure: The Champion Solution to the 2026 BEHAVIOR Challenge**](https://arxiv.org/abs/2612.35965) | arXiv | 2026-12 | HiPhys-RSI 的冻结视觉编程智能体根据执行视频和失败修复机器人流程，知识保存在程序与约束中，并可路由至程序或 VLA；下游 VLA 训练另计。 | [论文](https://arxiv.org/abs/2612.35965) |
| [**Keep Moving, Robot (AsyncRUA)**](https://arxiv.org/abs/2612.35234) | arXiv | 2026-12 | AsyncRUA 在当前动作执行时预测下一末端指令，用新图像修正并混合目标以保持运动连续；其贡献是原生视觉 RUA 周围的调度。 | [论文](https://arxiv.org/abs/2612.35234) |
| [**InfiniRUA: Asynchronous Context Compaction for Continuous Robot Use**](https://arxiv.org/abs/2612.32891) | arXiv | 2026-12 | 分离活动视觉机器人上下文和已完成任务历史，并异步压缩；四次十小时仿真揭示 token／吞吐权衡及指令记忆失败，不能认定普遍提效。 | [论文](https://arxiv.org/abs/2612.32891) |
| [**Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding**](https://arxiv.org/abs/2612.32974) | arXiv | 2026-12 | 冻结 VLM 预测动作、目标和几何类别，由检查、深度定位及执行反馈修正三维操作航点，无策略训练。 | [论文](https://arxiv.org/abs/2612.32974) |
| [**MXI-RoboICL: Geometry-Aware Embodied In-Context Learning**](https://arxiv.org/abs/2612.31854) | arXiv | 2026-12 | 冻结 VLM 在固定上下文预算内接收几何对齐演示转移和当前视觉／机器人反馈，包括拍摄时相机位姿和抓取叠加信息，用于单次演示操作。 | [论文](https://arxiv.org/abs/2612.31854) |
| [**DexSkydive: Real-Time Computer-Use Agents Steer In-Hand Manipulation through a Curve Dynamics Model**](https://arxiv.org/abs/2612.30130) | arXiv | 2026-12 | 视觉智能体通过曲线式机器人界面操控灵巧手，曲线动力学模型和冻结残差控制器处理快速接触；收录的是经 GUI 的机器人控制。 | [论文](https://arxiv.org/abs/2612.30130) |
| [**From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation**](https://arxiv.org/abs/2612.31068) | arXiv | 2026-12 | 持久移动操作运行时把视觉／空间访问、异步动作事件、主动协调与证据记忆连接到连续请求中，主模型与执行器保持不变。 | [论文](https://arxiv.org/abs/2612.31068) |
| [**Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators**](https://arxiv.org/abs/2612.30328) | arXiv | 2026-12 | 开发阶段多模态智能体利用仿真反馈协同设计模块化机械臂形态和可执行控制策略；收录视觉策略开发，而非仅形态评分。 | [论文](https://arxiv.org/abs/2612.30328) |
| [**AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning**](https://arxiv.org/abs/2612.31345) | arXiv | 2026-12 | 互补感知／执行工具构成紧凑视觉智能体的 harness；反思引导的探索从致错轮次重新开始，产生用于模型自训练的恢复轨迹。 | [论文](https://arxiv.org/abs/2612.31345) · [项目](https://auro-rua.github.io/) |
| [**Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness**](https://arxiv.org/abs/2612.30218) | arXiv | 2026-12 | VLM 根据原始帧、轨迹和结果的联想记忆监督局部 VLN 执行，多层验证在无参数训练条件下修正新任务中的导航。 | [论文](https://arxiv.org/abs/2612.30218) |
| [**PEAR-Go: Learning to Use Robots Efficiently**](https://arxiv.org/abs/2612.29072) | arXiv | 2026-12 | 沿用 PEAR 的视觉末端接口，结合原子任务训练和思考额度奖励；动作感知上下文裁剪移除已完成子任务的推理与图像，不能仅凭 token 节省认定实时控制。 | [论文](https://arxiv.org/abs/2612.29072) · [GitHub](https://github.com/czg1225/PEAR-Go) |
| [**Native-RUA: Learning to Use Robots Beyond Action Policies**](https://arxiv.org/abs/2612.28879) | arXiv | 2026-12 | 开放 VLM 从 RGB 和状态编写 Python 子目标，经标定三维锚点定位二维目标，并接收受控执行回执；带状态版本的记忆会刷新陈旧观测。 | [论文](https://arxiv.org/abs/2612.28879) |
| [**GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?**](https://arxiv.org/abs/2612.28344) | arXiv | 2026-12 | 开发阶段结合视觉／触觉反馈和手部物理知识，跨本体改进几何条件化代码策略；测试时为独立程序，而非持续在线 VLM 决策。 | [论文](https://arxiv.org/abs/2612.28344) |
| [**Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents**](https://arxiv.org/abs/2612.27860) | arXiv | 2026-12 | 冻结 VLM 复盘图像、动作和结果，从成功与失败中归纳可复用策略；可选演示上下文减少探索，不做梯度更新。 | [论文](https://arxiv.org/abs/2612.27860) |
| [**ATHENA: A Task-agnostic Harness for Embodied Navigation Agents**](https://arxiv.org/abs/2612.27944) | arXiv | 2026-12 | 任务无关的 VLM 导航 harness 暴露感知、移动工具与原始动作；模型自主选择观测和动作时机，覆盖指令跟随、搜索与图像目标导航。 | [论文](https://arxiv.org/abs/2612.27944) |
| [**XR-Harness: Unified Embodiment Primitives for Physical Foundation Models**](https://arxiv.org/abs/2612.26417) | arXiv | 2026-12 | 运行时可发现的本体原语连接视觉推理、多速率执行、验证与干预，共享协议在仿真和真实多臂平台记录结构化物理经验。 | [论文](https://arxiv.org/abs/2612.26417) · [GitHub](https://github.com/X-Square-Robot/xr-harness) |
| [**Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments**](https://arxiv.org/abs/2612.26639) | arXiv | 2026-12 | 开发阶段智能体利用场景证据在数字孪生中修订嵌套代码策略状态图；部署程序依靠局部视觉监控与恢复分支运行，无在线 LLM 调用。 | [论文](https://arxiv.org/abs/2612.26639) |
| [**StreamRUA: Full-Duplex Streaming Robot-Use Agents**](https://arxiv.org/abs/2612.26902) | arXiv | 2026-12 | 在生成过程中流式执行动作原语，逐条对照实时几何／状态检查，小漂移局部修正，大变化或人工打断则清空陈旧队列，无模型再训练。 | [论文](https://arxiv.org/abs/2612.26902) |
| [**Scaling Unattended Evolution of Robot-Use Agents in the Real World (COHERE)**](https://arxiv.org/abs/2612.27471) | arXiv | 2026-12 | COHERE 分离执行、复位和异步撰写复核智能体，将真机轨迹整理为可跨本体复用的验证技能与工具；产物演化不更新模型权重。 | [论文](https://arxiv.org/abs/2612.27471) |
| [**CHIMERA: Compact Hybrid Intelligence for Precise Long-Horizon Robotic Assembly**](https://arxiv.org/abs/2612.24612) | arXiv | 2026-12 | 视觉规划器编排学习技能和模型控制技能，验证完成后推进装配；人工参与的残差学习改进下游精密技能，不更新高层 VLM。 | [论文](https://arxiv.org/abs/2612.24612) |
| [**SkillGEM: Agentic Skill Discovery through Action-Effect Mining - A Case Study on Real-World Robot Garment Manipulation**](https://arxiv.org/abs/2612.25417) | arXiv | 2026-12 | 视觉衣物操作智能体挖掘预期与实际效果差异，在困难观测上验证候选技能，冻结技能库后迁移至未见衣物。 | [论文](https://arxiv.org/abs/2612.25417) |
| [**RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation**](https://arxiv.org/abs/2612.24939) | arXiv | 2026-12 | 视觉编程智能体将场景重建为预演沙箱，在实际执行前检查任务规格并同步物理证据，将成功修复保留为技能。 | [论文](https://arxiv.org/abs/2612.24939) |
| [**ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree**](https://arxiv.org/abs/2612.24235) | arXiv | 2026-12 | VLM 视觉预演拟议 TCP 轨迹、查询三维点并批准或修正运动；离线 RSI 更新共享阶段技能树，动作源和决策模型权重冻结。 | [论文](https://arxiv.org/abs/2612.24235) |
| [**Built for the Long Run: Sustained Mobile Manipulation under Incomplete Knowledge and Execution Uncertainty (RAI)**](https://arxiv.org/abs/2612.21816) | arXiv | 2026-12 | 该文的 RAI 移动操作智能体维护空间知识、主动刷新缺失或陈旧证据，在执行偏离时干预后重规划；与同名 RobotecAI 框架区分。 | [论文](https://arxiv.org/abs/2612.21816) |
| [**AtomHarness: Atomic-Level Harnessing for Efficient Robot-Use Agents**](https://arxiv.org/abs/2612.22959) | arXiv | 2026-12 | 视觉任务规划器选择由解析或冻结 VLA 技能执行的原子动作，只在失败时重新调用智能体而非每步调用，无需任务记忆或模型微调。 | [论文](https://arxiv.org/abs/2612.22959) |
| [**LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution**](https://arxiv.org/abs/2612.22771) | arXiv | 2026-12 | 视觉 Task Agent 维护分层任务图，根据观测与记忆重规划并验证目标，Omni Agent 并行处理多用户对话与打断。 | [论文](https://arxiv.org/abs/2612.22771) |
| [**Auto-Insert: A Code-as-Policies Framework for Contact-Rich Manipulation**](https://arxiv.org/abs/2612.22108) | arXiv | 2026-12 | 开发阶段编程智能体通过标定视觉／运动参考、分阶段诊断和机器人试次生成独立接触控制器；所报告 CaP 闭环不依赖演示或动作策略训练。 | [论文](https://arxiv.org/abs/2612.22108) · [GitHub](https://github.com/dexmal/Auto-Insert) |
| [**PRIORA: Integrating Multimodal Reasoning and Learned Action Priors for Generalist Robot Manipulation**](https://arxiv.org/abs/2612.22936) | arXiv | 2026-12 | 多模态智能体结合场景观测审查学习模型的动作提案，经共享接口保留、修正或替换提案，并调整后续局部指令。 | [论文](https://arxiv.org/abs/2612.22936) |
| [**Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents**](https://arxiv.org/abs/2612.22791) | arXiv | 2026-12 | 为视觉智能体加入后验深度标定、失败跟踪、主动腕部验证和局部抓取搜索；可选 B-AWR 利用紧凑贝叶斯遥测适配主控开放 VLM。 | [论文](https://arxiv.org/abs/2612.22791) · [GitHub](https://github.com/DataArcTech/Bayesian-RUA) |
| [**Emerge-Harness: Harnessing Skill-Specialized VLA for Robot Use Agent System**](https://arxiv.org/abs/2612.22178) | arXiv | 2026-12 | Skill4Harness 的视觉任务智能体选择专用 VLA 技能、局部指令与调用预算，并根据结果重规划；交互数据更新下游专家适配器，不更新任务智能体。 | [论文](https://arxiv.org/abs/2612.22178) |
| [**Emerge-ICL: A Unified Interaction Context for Robot Use Agent System**](https://arxiv.org/abs/2612.22199) | arXiv | 2026-12 | RUA-ICL 结合参考演示、执行历史和叠加于图像的 VLA 轨迹预览；多模态智能体选择执行长度、局部修正或几何动作，两级模型均冻结。 | [论文](https://arxiv.org/abs/2612.22199) |
| [**RTGR: Request, Teach, Ground, and Reuse for Agentic Robot Skill Learning through Kinesthetic Teaching**](https://arxiv.org/abs/2612.20904) | arXiv | 2026-12 | 视觉编程智能体在动作失败后请求动觉示教，将实测相对轨迹转成可复用参数技能，验证后根据当前观测定位复用。 | [论文](https://arxiv.org/abs/2612.20904) |
| [**APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution**](https://arxiv.org/abs/2612.20788) | arXiv | 2026-12 | 根据规划／错误重要性在端云模型间路由机器人决策，结合共享 VLA 服务和紧凑工具消息；路由与运行时优化本身不属于 VLM 后训练。 | [论文](https://arxiv.org/abs/2612.20788) · [GitHub](https://github.com/RLinf/APXinf-robo) |
| [**Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks**](https://arxiv.org/abs/2612.20497) | arXiv | 2026-12 | 冻结 VLM 选择 MCP 导航工具，统一建图、记忆目标召回、搜索与指令跟随，并在请求间共享度量拓扑和 RGB-D 关键帧地图。 | [论文](https://arxiv.org/abs/2612.20497) |
| [**DemoEvo: Agentic Evolution beyond a Single Human Demonstration toward Deployable Robot Skills**](https://arxiv.org/abs/2612.19550) | arXiv | 2026-12 | 开发阶段将依赖仿真真值位姿的程序逐步修复为仅用 RGB-D 的接口，冻结程序独立部署；提炼的技能文档也供在线智能体使用，不等同于主控模型训练。 | [论文](https://arxiv.org/abs/2612.19550) |
| [**Self-Shot In-Context Learning for Robot-Use Agents**](https://arxiv.org/abs/2612.20074) | arXiv | 2026-12 | 冻结 VLM 交替执行与复盘，将交互前后图像和实际夹爪动作整理为可更新的自生成演示；失败回合也可贡献上下文，不更新权重。 | [论文](https://arxiv.org/abs/2612.20074) · [项目](https://ai-nuts.github.io/self-shot/) |
| [**Understanding Active Perception in MLLM-Based Robot Policies**](https://arxiv.org/abs/2612.20083) | arXiv | 2026-12 | MLLM 操作策略自主决定是否及从何处获取额外视角，并用于动作决策；需区分特权完整场景视图生成与仅用 RGB-D 的配置。 | [论文](https://arxiv.org/abs/2612.20083) |
| [**Bri4Dge: Bridging Agent Reasoning with World Model Prediction through 4D Point Steering**](https://arxiv.org/abs/2612.19475) | arXiv | 2026-12 | 视觉智能体检查并编辑世界模型预测的度量点轨迹，模型据此重新生成未来并解码动作；世界模型训练不属于规划器后训练。 | [论文](https://arxiv.org/abs/2612.19475) |
| [**PLAMI: Efficient Robot Agents for Long-Horizon Manipulation**](https://arxiv.org/abs/2612.19034) | arXiv | 2026-12 | 视觉智能体为冻结 VLA 规划子任务，通过紧凑视觉执行报告监控，并依据机器人可获得的信息决定重试或直接控制干预。 | [论文](https://arxiv.org/abs/2612.19034) |
| [**ReCaP: Resumable Code as Policy with On-Demand LLM Recovery**](https://arxiv.org/abs/2612.17848) | arXiv | 2026-12 | 编译后的机器人代码由局部监控器执行，仅在扰动时调用恢复智能体；外部化程序状态与阶段契约支持视觉恢复后继续执行。 | [论文](https://arxiv.org/abs/2612.17848) |
| [**Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces**](https://arxiv.org/abs/2612.18627) | arXiv | 2026-12 | 最小完备机器人接口向输出简洁 Python 的 VLM 暴露定位与运动原语，RUAInfer 加速服务；仿真 SFT 训练模型，不使用 RL 或真机轨迹。 | [论文](https://arxiv.org/abs/2612.18627) |
| [**TERN: Training-Free, Interaction-Efficient Reasoning and Execution for Agentic Navigation**](https://arxiv.org/abs/2612.18284) | arXiv | 2026-12 | 冻结 VLM 从多视图图像选择导航目标和观测时机，几何执行器实现运动，无需学习检测、分割或航点模块。 | [论文](https://arxiv.org/abs/2612.18284) |
| [**Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot**](https://arxiv.org/abs/2612.18668) | arXiv | 2026-12 | S2 查看视觉动作预测并编排操作与全身技能，以历史记忆支持恢复；Policy RSI 更新 VLA/WAM 工具，Harness RSI 更新经验，不能据此认定 S2 接受参数训练。 | [论文](https://arxiv.org/abs/2612.18668) |
| [**Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent**](https://arxiv.org/abs/2612.16356) | arXiv | 2026-12 | 同一 VLM 在统一流中切换推理／工具调用与连续轨迹块；混合智能体接口使其区别于仅输出动作的常规 VLA，离线 SFT 更新 VLM。 | [论文](https://arxiv.org/abs/2612.16356) |
| [**PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent**](https://arxiv.org/abs/2612.17172) | arXiv | 2026-12 | VLM 编写融合末端命令与工具调用的代码，用行级残余上下文推理保留语义；通过仿真蒸馏和 RL 训练主控，与 PyRUA-Lean v0.1 区分。 | [论文](https://arxiv.org/abs/2612.17172) · [项目](https://dagroup-pku.github.io/PyRUA-Lean/coder/) |
| [**RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding**](https://arxiv.org/abs/2612.15093) | arXiv | 2026-12 | 冻结 VLM 组合运动块，训练后的注意力探针定位目标，多速率运行时执行连续控制；探针训练不等于决策 VLM 后训练。 | [论文](https://arxiv.org/abs/2612.15093) |
| [**FlashRUA: Slow-Early, Fast-Late Robot-Use Agents via Amortized Action Queues, Quick Preemption, and Queue-Level RL**](https://arxiv.org/abs/2612.13580) | arXiv | 2026-12 | 视觉规划器生成摊销动作队列，局部终止与视觉抢占位于模型之下；可选主控 SFT／RL 在仿真汉诺塔上报告，需与冻结模型操作实验区分。 | [论文](https://arxiv.org/abs/2612.13580) |
| [**Mixed-Initiative Hierarchical Robot Control with Procedural Memory (MIRA)**](https://arxiv.org/abs/2612.08595) | arXiv | 2026-12 | MIRA 的视觉 System 2 经 SFT 学习规划、执行判断和经验总结，进度感知 System 1 触发交接；另一个配置由编程智能体替换 System 2，调用冻结 System 1。 | [论文](https://arxiv.org/abs/2612.08595) |
| [**Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents**](https://arxiv.org/abs/2612.05002) | arXiv | 2026-12 | ManipISA 向视觉规划器提供具有明确动作语义的交互代码接口，后端计算运动并检查目标是否达成，视觉／状态回执驱动重规划，无特权输入。 | [论文](https://arxiv.org/abs/2612.05002) · [GitHub](https://github.com/Harbara-Ai/ManipISA) |
| [**Situated Learning: Grounding Actions in Task Context**](https://arxiv.org/abs/2612.03264) | arXiv | 2026-12 | Situated Agent 根据演示提取的阶段图与物理契约选择异构技能，确认结果后再推进；阶段 VLA 技能训练不代表规划模型参数更新。 | [论文](https://arxiv.org/abs/2612.03264) |
| [**StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents**](https://arxiv.org/abs/2612.37232) | arXiv | 2026-12 | 全双工模型接收机械臂实时画面与语音更正，在机械臂运动过程中给出目标位置；可达性控制器保留同一段运动仍能完成的最可能请求集合。在仿真 Fetch 机械臂上评测，其分离定律在七种机械臂上验证 | [GitHub](https://github.com/mikamikasuki/StreamingRUA) |
| [**FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning**](https://xiyuanyang45.github.io/FlashRobo/paper/FlashRobo.pdf) | 技术报告 | 2026-12 | 沿用 PEAR 式视觉闭环，VLM 推理后输出末端位姿与夹爪指令，由逆运动学执行；结合自身 rollout 训练的 DFlash2、NVFP4 量化与双 GPU 解码 megakernel 加速推理。仿真成功率使用 BF16 模型，速度通过 2× B300 上的回合回放测量 | [GitHub](https://github.com/xiyuanyang45/FlashRobo) · [项目](https://xiyuanyang45.github.io/FlashRobo/) |
| [**Fast-RUA: Post-Training a Real-Time Robot-Use Agent**](https://arxiv.org/abs/2612.06021) | arXiv | 2026-12 | VLM 根据相机画面与执行反馈，通过持久 Python 会话选择感知与运动调用；专用 3D 定位与测量工具减轻空间计算负担；智能体决策延迟低于一秒，物理运动由机器人控制器执行 | [GitHub](https://github.com/roboterax/Fast-RUA) · [项目](https://roboterax.github.io/Fast-RUA/) |
| [**Robots Should Not Start Over (SnowBall)**](https://arxiv.org/abs/2612.05284) | arXiv | 2026-12 | 冻结的执行 VLM 结合预览反馈选择末端位姿、夹爪目标和观测时机；记忆智能体积累带条件的案例与证据，不更新模型参数 | [论文](https://arxiv.org/abs/2612.05284) |
| [**Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents**](https://arxiv.org/abs/2612.13193) | arXiv | 2026-12 | 智能体根据执行反馈修订指令和工具，将感知、运动与失败恢复流程整理成可跨任务调用的技能。适配新任务时更新策略说明，模型权重保持固定。 | [全文](https://arxiv.org/html/2612.13193v1) · [GitHub](https://github.com/robota-ai/robota) |
| [**Kinex: One Self-Improving Agent for Every Robot**](https://arxiv.org/abs/2612.12448) | arXiv | 2026-12 | 视觉智能体查看相机画面，通过异步 Python 程序操作 ROS 2 设备。它可以生成独立执行的任务程序，也可以积累由智能体在运行时选择的技能。 | [全文](https://arxiv.org/html/2612.12448v1) · [GitHub](https://github.com/stacx-lab/kinex) |
| [**SenseNova-RoboRSI**](https://github.com/OpenSenseNova/SenseNova-RoboRSI) | 项目／作者报告 | 2026-11* | 模型与 harness 协同演化，融合代码策略和 VLA 工具 | [GitHub](https://github.com/OpenSenseNova/SenseNova-RoboRSI) · [报告](https://huggingface.co/blog/sensenova/roborsi) |
| [**Coarse Intent, Fine Physics: Returning Latent Forecasts to a Planning Agent**](https://arxiv.org/abs/2611.40988) | arXiv | 2026-11 | 视觉规划智能体标记物体点，查看叠加于当前图像的冻结世界模型预测，修订后执行预览的动作序列；证据来自仿真 Push-T。 | [论文](https://arxiv.org/abs/2611.40988) · [GitHub](https://github.com/HCPLab-SYSU/CIFP) |
| [**Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents (X-Harness)**](https://arxiv.org/abs/2611.34778) | arXiv | 2026-11 | X-Harness 研究视觉规划器何时编写策略代码、调用冻结 VLA/WAM、使用工具或干预执行，通过固定底层模型开展 harness 对照实验。 | [论文](https://arxiv.org/abs/2611.34778) |
| [**ForceHarness: Turning Force into Action and Physics for Frozen Frontier Models**](https://arxiv.org/abs/2611.21099) | arXiv | 2026-11 | 冻结多模态智能体调用局部力控原语，接收带不确定性的物理量而非原始力流；接触事件终止把快速闭环留在模型之下，无智能体微调。 | [论文](https://arxiv.org/abs/2611.21099) |
| [**On Agentic Manipulation Policies (AMP1)**](https://arxiv.org/abs/2611.09892) | arXiv | 2026-11 | AMP1 让通用多模态模型持续参与单臂、双臂和移动操作决策，持久记忆支持经验复用，无需演示或任务专用模型训练。 | [论文](https://arxiv.org/abs/2611.09892) · [项目](https://apple-aiml-research.github.io/ml-amp/) |
| [**CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation**](https://arxiv.org/abs/2611.40563) | arXiv | 2026-11 | 自适应执行监控、保留状态的控制交接，以及跨试次复用经验与工具 | [论文](https://arxiv.org/abs/2611.40563) |
| [**PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents**](https://arxiv.org/abs/2611.33144) | arXiv | 2026-11 | **开发阶段 VLM 主控：** 编程智能体借助观测与执行反馈发现、验证和改进双手灵巧操作程序；部署时运行冻结程序，无需在线模型调用；不属于模型参数后训练 | [论文](https://arxiv.org/abs/2611.33144) |
| [**RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation**](https://arxiv.org/abs/2611.32016) | arXiv | 2026-11 | LiteHarness：结合紧凑分层记忆的感知／规划／控制工具 | [GitHub](https://github.com/aim-uofa/RoboHarness-RL) · [项目](https://aim-uofa.github.io/RoboHarness-RL/) |
| [**PyRUA-REAL: Robot Exploration and Adaptive Learning through RSI in the Real World**](https://arxiv.org/abs/2611.06768) | arXiv | 2026-11 | **开发阶段主控与在线辅助：** VLM 从物理交互中改进程序；冻结程序独立部署，网线插入则保留阶段间模型视觉判断与决策，并包含人工复核；两类结果需区分 | [论文](https://arxiv.org/abs/2611.06768) |
| [**HITCH: Teaching a Vision-Language Model to Operate a Humanoid through a Whole-Body Harness**](https://arxiv.org/abs/2611.08039) | arXiv | 2026-11 | 将 VLM 选定的图像点转换为三维测量；VLM 通过学习得到的全身跟踪器下达骨盆、躯干、双手、行走和视线指令 | [项目](https://hitch.axell.top/) |
| [**Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation**](https://arxiv.org/abs/2611.29377) | arXiv | 2026-11 | VLM 借助可复用提示技能理解视觉、力与触觉反馈，并选择接触动作；柔顺控制器调节执行过程；无需微调 VLM | [GitHub](https://github.com/NTUMARS/Contact-Harness) · [项目说明](https://github.com/NTUMARS/ContactHarness) |
| [**Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation**](https://arxiv.org/abs/2611.41846) | arXiv | 2026-11 | 外层编程智能体构建定位器、VLA 技能和脚本；部署时 VLM 在每个阶段选择工具并检查新图像。训练更新的是工具，而非控制 VLM | [项目](https://galaxygeneralrobotics.github.io/Harness-2/) |
| [**RePlan-VLA: Progress-Aware Replanning for Long-Horizon Vision-Language-Action Models**](https://arxiv.org/abs/2611.23843) | arXiv | 2026-11 | VLM 规划器依据视觉进度／错误反馈，为冻结 VLA 选择并修订子任务；SFT 更新的是进度评估器，而非规划器 | [论文](https://arxiv.org/abs/2611.23843) |
| [**Auriga Technical Report: A Task-Agnostic Agent Harness for Zero-Shot Embodied Manipulation**](https://auriga.stelledge.com/assets/docs/Auriga-Technical-Report.pdf) | 技术报告 | 2026-11 | VLM 通过直接工具调用或分阶段 Python 程序作出任务决策；标定三维几何、双臂原语、运动预览和中断反馈支持零样本仿真操作 | [报告](https://auriga.stelledge.com/assets/docs/Auriga-Technical-Report.pdf) |
| [**RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling**](https://arxiv.org/abs/2611.40946) | arXiv | 2026-11 | VLM 在机器人运动期间调度技能，利用待完成回执、条件后续调用、新观测和技能中途打断作出决策；VLA 与运动技能作为执行工具 | [论文](https://arxiv.org/abs/2611.40946) |
| [**Skeptic: Grounding Failure Diagnosis for Robot Skill Discovery**](https://arxiv.org/abs/2611.33560) | arXiv | 2026-11 | **开发阶段 VLM 主控：** 冻结的视觉编程智能体根据执行证据修复程序并验证可复用技能，调用 SAM 3、Contact-GraspNet 和 cuRobo 工具；留出种子上评测选定程序，不代表持续在线 VLM 主控或模型参数后训练 | [论文](https://arxiv.org/abs/2611.33560) |
| [**EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL**](https://arxiv.org/abs/2611.26196) | arXiv | 2026-11 | 统一的先思考后编码接口使 VLM 能够安排观测并执行 Python，使用原始图像和七维末端控制；无需学习得到的动作解码器或高层操作原语 | [论文](https://arxiv.org/abs/2611.26196) |
| [**RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments**](https://arxiv.org/abs/2611.31002) | arXiv | 2026-11 | 编程智能体读取相机图像与关节状态，通过 Python 发送单步动作或动作序列。独立验证器在回合结束后评分。 | [GitHub](https://github.com/Einsia/RoboUniverse-10K) |
| [**Democratizing Robot-Use Agents: A Unified Harness with Open Models**](https://arxiv.org/abs/2611.01560) | arXiv | 2026-11 | uni-robot-agent 将图像与采集时的相机标定、机器人状态绑定。开放权重 VLM 据此定位目标、编写几何计算代码，并在仿真和实机中指挥操作。 | [GitHub](https://github.com/Open-RUA/uni-robot-agent) |
| [**HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World**](https://arxiv.org/abs/2610.23479) | arXiv | 2026-10 | 共享机器人 API、持久 Python 沙箱、标定感知及预演／错误回执支持跨仿真和真机的视觉编程智能体；v4 还报告 HexaRUA-27B 的 SFT 与 RL。 | [论文](https://arxiv.org/abs/2610.23479) · [GitHub](https://github.com/HexaFuture/HexaShell) |
| [**Scaling Online Exploration for Robot Agents**](https://arxiv.org/abs/2610.22496) | arXiv | 2026-10 | RAX 让视觉编程智能体探索任务、测试感知控制程序并保存验证技能；提交程序在留出场景独立评测，需与在线智能体策略区分。 | [论文](https://arxiv.org/abs/2610.22496) |
| [**SEAR: Self-Evolving Agentic Robotics**](https://arxiv.org/abs/2610.18792) | arXiv | 2026-10 | 在受控练习预算和经验保留条件下，评测视觉智能体在线操作、开发代码策略或研究下游策略；主表仅对应视觉控制／代码配置。 | [论文](https://arxiv.org/abs/2610.18792) |
| [**RobotUse: Allocating Computation, Context, and Decisions**](https://arxiv.org/abs/2610.04929) | arXiv | 2026-10 | 视觉智能体选择目标与位姿，后端处理几何与控制；子目标局部上下文和持久经验手册组织执行证据与跨任务经验。 | [论文](https://arxiv.org/abs/2610.04929) · [GitHub](https://github.com/robotuse-team/RobotUse) |
| [**CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic**](https://arxiv.org/abs/2610.40799) | arXiv | 2026-10 | 低层感知、几何、带保护的运动与执行回执；无需 VLA 技能 | [项目](https://waltstephen.github.io/captain/) |
| [**Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens (PyRUA-Lean)**](https://arxiv.org/abs/2610.01939) | arXiv | 2026-10 | Python 代码单元组合原语，支持局部检查／重试与选择性观测；部分配置使用 VLA 工具 | [论文](https://arxiv.org/abs/2610.01939) · [GitHub](https://github.com/DAGroup-PKU/PyRUA-Lean) |
| [**CLARO: Clutter Aware Robot Orchestrator for Open-Vocabulary Grasping using VLM Agents**](https://arxiv.org/abs/2610.24016) | arXiv | 2026-10 | VLM 借助记忆主导抓取／推动规划与失败恢复；检测、分割和六自由度抓取模型为杂乱场景提供执行工具 | [论文](https://arxiv.org/abs/2610.24016) |
| [**EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence**](https://arxiv.org/abs/2610.18867) | arXiv | 2026-10 | VLM 编程智能体查看相机图像，并根据反馈编写、执行和修订机器人程序；仿真 Playground 经验积累为供新场景使用的 Skills 和 Lessons，不更新权重 | [GitHub](https://github.com/Einsia/EmbodiedEvo) · [项目](https://lab.einsia.ai/embodiedevo/) |
| [**From VLM Planners to Robotic Agents: Self-Evolving Harnesses for History-Dependent Manipulation (SERA)**](https://arxiv.org/abs/2610.29560) | arXiv | 2026-10 | VLM 根据近期图像、任务历史和执行反馈，为固定 VLA 执行器选择指令；基于交互轨迹的自演化修订上下文与规划规则，而非 VLM 权重 | [论文](https://arxiv.org/abs/2610.29560) |
| [**ChunkAct: Action Chunking for Agentic Robotics**](https://arxiv.org/abs/2610.18874) | arXiv | 2026-10 | 将记忆编译为由感知、解析运动和冻结 VLA 调用组成的可复用动作块；视觉规划器选择动作块，并通过重新观察、重新定位或选择替代动作处理带类型的失败反馈；不更新权重 | [论文](https://arxiv.org/abs/2610.18874) |
| [**Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics (ZAP)**](https://arxiv.org/abs/2610.35817) | arXiv | 2026-10 | VLM 通过仿真与真实机器人共享的工具接口直接选择末端位姿；视觉观测和执行反馈指导后续运动，无需学习得到的动作策略或抓取生成器 | [论文](https://arxiv.org/abs/2610.35817) |
| [**OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies**](https://arxiv.org/abs/2610.02459) | arXiv | 2026-10 | 视觉编程智能体通过机器人原生接口按需获取相机画面，编写测量与运动代码，再根据腕部相机图像和夹爪反馈检查抓取结果或重试。 | [全文](https://arxiv.org/html/2610.02459v1) · [GitHub](https://github.com/terminalworld/OpenRUA) |
| [**SimEX: Simulation-Integrated Robotics AutoResearch**](https://arxiv.org/abs/2609.38982) | arXiv | 2026-09 | 开发阶段编程智能体在仿真中探索并改进机器人工具，再用少量真机试次同时修复工具库与仿真器；仿真作为实验环境而不仅是策略训练数据。 | [论文](https://arxiv.org/abs/2609.38982) |
| [**Scale and Selection: What Makes Automatic Harness Evolution Work for Visual-Interface Robot Agents**](https://arxiv.org/abs/2609.39304) | arXiv | 2026-09 | 优化智能体利用批量 rollout 和优胜者选择修订视觉机器人智能体的提示、工具与规则；机器人通过三维视觉界面暴露，下游策略蒸馏不属于主控 VLM 后训练。 | [论文](https://arxiv.org/abs/2609.39304) |
| [**Make Code as Policy Great Again: Frontier Agents Write, Call, and Evolve Robot Tools**](https://arxiv.org/abs/2609.39018) | arXiv | 2026-09 | URAI 将编写、验证运动工具的智能体与根据视觉反馈选择和参数化工具的执行智能体分开；完整工具调用后重新决策，跨回合保留工具但不更新模型权重。 | [论文](https://arxiv.org/abs/2609.39018) |
| [**MotorMind: Scaffolding General Vision Language Models for Zero-Shot Robot Manipulation**](https://arxiv.org/abs/2609.38078) | arXiv | 2026-09 | 通用 VLM 根据观测和反馈选择中层动作，由确定性控制执行，并异步监控和更新记忆；无需动作专家、编程智能体或独立定位模型。 | [论文](https://arxiv.org/abs/2609.38078) |
| [**RACaP: Agentic Reasoning, Acting, and Coding as Policies for Evolvable Robot Learning**](https://arxiv.org/abs/2609.29394) | arXiv | 2026-09 | 开发阶段演化类型化 Policy API 与 harness；运行时 ReAct 根据视觉反馈和记忆选择冻结 API 并恢复失败，不现场改写源码；紧凑 VLM 蒸馏学习决策。 | [论文](https://arxiv.org/abs/2609.29394) |
| [**Generalizing Manipulation Skills with a Local Coding Agent**](https://arxiv.org/abs/2609.26499) | arXiv | 2026-09 | 本地开放 VLM 在运动学和传统视觉服务之上编写、调试代码控制真实 UR3e，评测物体与任务变化，而非训练通用动作策略。 | [论文](https://arxiv.org/abs/2609.26499) |
| [**In-Context Robot Learning with VLM Agents**](https://arxiv.org/abs/2609.19138) | arXiv | 2026-09 | GPT-Policy 为冻结 VLM 整理演示和交互上下文，将视觉决策与标定几何、动作分块和执行反馈结合，不进行测试时参数更新。 | [论文](https://arxiv.org/abs/2609.19138) · [GitHub](https://github.com/cheng-haha/GPT-Policy) |
| [**RoboICL: Embodied In-Context Learning with GPT-6 Astra**](https://arxiv.org/abs/2609.34261) | arXiv | 2026-09 | 演示上下文与锚定交互记忆；无需机器人专用参数更新或学习得到的 VLA | [GitHub](https://github.com/Mosi-AI/RoboICL) |
| [**World Action Agent: Harnessing VLMs for Robot Manipulation via World Action Rehearsal**](https://arxiv.org/abs/2609.29964) | arXiv | 2026-09 | 主 VLM 通过以接触位置为中心的视图、可编辑动作预演和视觉纠偏操控原语；Imagination 与 Skill 智能体提供工具支持 | [论文](https://arxiv.org/abs/2609.29964) |
| [**RoboHarness: Minimal Coding Harness, General Robot Agents**](https://arxiv.org/abs/2610.14018) | arXiv | 2026-09 | VLM 编程智能体读取视觉观测、编辑工作空间中的工具，并通过最小关节级接口监督异步机器人程序 | [论文](https://arxiv.org/abs/2610.14018) · [GitHub](https://github.com/BinceQu/RoboHarness) |
| [**Show-Harness: Just a VLM Agent Can Play Robots**](https://arxiv.org/abs/2609.10522) | arXiv | 2026-09 | VLM 根据视觉观测选择细粒度语义动作；机器人形态专用的确定性解释器负责执行，GUMI 用于收集演示 | [GitHub](https://github.com/showlab/Show-Harness) |
| [**Agent as Policy for Robotic Manipulation**](https://arxiv.org/abs/2609.12541) | arXiv | 2026-09 | 视觉编程智能体在整个执行过程中控制真实机器人：检查图像、编写程序、下达运动指令，并根据物理反馈修订行为 | [论文](https://arxiv.org/abs/2609.12541) |
| [**Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation**](https://arxiv.org/abs/2609.29389) | arXiv | 2026-09 | VLM 借助标定深度、持久锚点、几何测量和抓取候选选择感知与运动工具，并依据执行回执决定下一步动作 | [项目](https://robo-harness.github.io/k1/) · [GitHub](https://github.com/Robo-Harness/k1) |
| [**Transferring the Intelligence of VLMs to Robotic Control (RoboDawn)**](https://arxiv.org/abs/2609.22966) | arXiv | 2026-09 | 冻结 VLM 根据视觉观测与上下文演示选择离散平移、旋转和夹爪动作；确定性接口执行这些动作，无需模型微调 | [项目](https://robodawn.top/) · [GitHub](https://github.com/Hugo-AGI/RoboDawn) |
| [**RoboHarn-Evo: Evolving Hierarchical Physical Knowledge for Self-Improving Robotic Manipulation**](https://arxiv.org/abs/2609.37583) | arXiv | 2026-09 | VLM 选择任务策略与相对物体的动作策略，再调用抓取、放置和接触工具；物理反馈推动跨回合任务／动作知识演化，不更新 VLM 参数 | [论文](https://arxiv.org/abs/2609.37583) |
| [**An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond (RoboProbe)**](https://arxiv.org/abs/2609.24170) | arXiv | 2026-09 | 在末端控制设置中，VLM 根据 RGB 图像、任务指令和实测机器人状态选择运动目标，执行接口校验指令并规划运动。 | [项目](https://roboprobe.org/) |
| [**Don't Drop the BATON: Long-Horizon Robot Manipulation via Agentic Subtask Exploration and Transition-aware Memory**](https://arxiv.org/abs/2608.16889) | arXiv | 2026-08 | 视觉验证器在冻结 VLA 调用前检查就绪状态；转移感知记忆保留子任务出入口条件和前瞻选择，将独立探索的技能组成长任务。 | [论文](https://arxiv.org/abs/2608.16889) |
| [**VLCP: Vision Language Control Policy Closed-Loop Code Replanning for Robot Manipulation**](https://arxiv.org/abs/2608.16978) | arXiv | 2026-08 | 冻结 VLM 根据多视角 RGB、本体感知和状态变化反复改写 Python 控制代码；跨回合积累可复用控制模块 | [论文](https://arxiv.org/abs/2608.16978) |
| [**Teach and Grow: An Agent-Centered Architecture for General Robot Learning**](https://arxiv.org/abs/2608.17209) | arXiv | 2026-08 | 冻结 VLM 从演示提炼 SkillBlocks，对工具进行落地与组合，检查实际效果并修复执行；学习更新显式技能与记忆，而非 VLM 参数 | [项目](https://tgl.changnie.top/) |
| [**PhyAgentOS: A Self-Evolving Operating System for Embodied Agents with Decoupled Cognitive Planning and Physical Execution**](https://arxiv.org/abs/2607.16636) | arXiv | 2026-07 | 以会话为中心的运行时通过可检查状态文件、证据验证和可复用记忆连接智能体规划与物理执行；本列表仅对应其视觉驱动机器人配置。 | [论文](https://arxiv.org/abs/2607.16636) · [GitHub](https://github.com/PhyAgentOS/PhyAgentOS-core) |
| [**Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents**](https://arxiv.org/abs/2607.08448) | arXiv | 2026-07 | 将冻结 VLA 作为可重试的接触密集操作原语，与解析原语和记忆结合 | [文档](https://rpent.readthedocs.io/en/latest/rst_source/awesome_works/harnessvla.html) |
| [**VIA: Visual Interface Agent for Robot Control**](https://arxiv.org/abs/2607.11119) | arXiv | 2026-07 | 现成视觉智能体在交互工作空间中查询像素并设置虚拟末端执行器位姿，控制操作与导航；无需机器人训练 | [论文](https://arxiv.org/abs/2607.11119) |
| [**ENPIRE: Agentic Robot Policy Self-Improvement in the Real World**](https://arxiv.org/abs/2606.19980) | CoRL 2026 | 2026-06 | 开发阶段智能体检查机器人执行证据、复位和验证试次，修订控制程序或学习流程；收录视觉程序改进配置，下游策略学习不等于决策 VLM 后训练。 | [论文](https://arxiv.org/abs/2606.19980) · [GitHub](https://github.com/NVlabs/ENPIRE) |
| [**ASPIRE: Agentic /Skills Discovery for Robotics**](https://arxiv.org/abs/2607.00272) | arXiv | 2026-06 | **程序开发与交互式执行：** VLM 根据多模态轨迹搜索、调试程序并积累技能；LIBERO-Pro／Robosuite 主要评测预先生成的程序，BEHAVIOR-1K 则依据当前轨迹逐块生成控制代码 | [论文](https://arxiv.org/abs/2607.00272) · [GitHub](https://github.com/NVlabs/ASPIRE) |
| [**Guava: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness**](https://arxiv.org/abs/2606.18363) | arXiv | 2026-06 | 研究迭代反馈、语义动作抽象与多模态观测 | [GitHub](https://github.com/hdacnw/guava-release) · [项目](https://guava-harness.github.io/) |
| [**Playful Agentic Robot Learning (RATs)**](https://arxiv.org/abs/2606.19419) | arXiv | 2026-06 | 视觉规划与验证指导自主机器人代码探索；测试时智能体组合冻结技能库并恢复失败，无需微调模型 | [项目](https://playful-rats.github.io/) |
| [**Sequential Planning via Anchored Robotic Keypoints (SPARK)**](https://arxiv.org/abs/2606.30613) | arXiv | 2026-06 | VLM 将标注图像与指令转换为固定技能上的带类型行为树；运行时关键点定位与局部检查支持执行，局部恢复耗尽后重新规划；无需模型微调 | [论文](https://arxiv.org/abs/2606.30613) |
| [**Foresight: Iterative Reasoning About Clues that Matter for Navigation**](https://arxiv.org/abs/2606.12550) | arXiv | 2026-06 | VLM 根据相机视图与语言目标提出并评判图像空间运动计划；轻量下游策略将修订后的计划转换为可执行的导航轨迹 | [论文](https://arxiv.org/abs/2606.12550) |
| [**Towards Long-horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models (VLAs-as-Tools)**](https://arxiv.org/abs/2605.13119) | arXiv | 2026-05 | VLM 负责全局规划、工具选择与失败恢复；VLA 工具执行有界的局部子任务，并提供事件触发的进度反馈。TAPT 训练 VLA 工具，而非主控 VLM | [论文](https://arxiv.org/abs/2605.13119) |
| [**RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks**](https://arxiv.org/abs/2603.11558) | arXiv | 2026-03 | VLM 元控制器在采集与部署中依据视觉信息编排学习到的正向／恢复策略原语，并共享任务上下文；技能策略改进不必然更新元控制器。 | [论文](https://arxiv.org/abs/2603.11558) · [GitHub](https://github.com/RoboClaw-Robotics/RoboClaw) |
| [**CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation**](https://arxiv.org/abs/2603.22435) | ICML 2026 | 2026-03 | **仅多模态 M2 配置：** 接收原始 RGB 的编程模型根据执行反馈修订机器人代码；CaP-Agent0 的文本 VDM 配置和文本编程模型 RL 不作为 VLM 主控的证据 | [GitHub](https://github.com/capgym/cap-x) · [项目](https://capgym.github.io/) |
| [**PhysMem: Scaling Test-Time Memory for Embodied Physical Reasoning**](https://arxiv.org/abs/2602.20323) | arXiv | 2026-02 | VLM 机器人规划器检索经验、假设和已验证的物理原理，通过针对性交互进行验证与应用；测试时更新记忆，而非模型权重 | [项目](https://phys-mem.github.io/) · [GitHub](https://github.com/haoyangli16/PhysMem) |
| [**MAESTRO: Orchestrating Robotics Modules with Coding Agents for Zero-Shot Generalist Robots**](https://arxiv.org/abs/2511.00917) | CoRL 2026 | 2025-11 | 视觉编程智能体依据视觉反馈编排感知、几何、规划与控制，并处理失败恢复；可选 VLA 作为可调用工具，代码与记忆改进不更新 VLM 参数 | [项目](https://maestro-robot.github.io/) · [GitHub](https://github.com/penn-pal-lab/maestro) |
| [**Reinforced Embodied Planning with Verifiable Reward for Real-World Robotic Manipulation (REVER / RoboFarseer)**](https://arxiv.org/abs/2509.25852) | arXiv | 2025-09 | VLM 生成子任务、检查完成情况、停止低层控制器或切换至下一子任务，并根据失败观测重新规划；控制器负责执行单个子任务 | [论文](https://arxiv.org/abs/2509.25852) |
| [**RoboDexVLM: Visual Language Model-Enabled Task Planning and Motion Control for Dexterous Robot Manipulation**](https://arxiv.org/abs/2503.01616) | arXiv | 2025-03 | VLM 利用技能库和记忆规划长时程灵巧操作并恢复失败；LangSAM 与 AnyGrasp 支持感知和抓取执行 | [GitHub](https://github.com/henryhcliu/robodex_vlm) · [项目](https://henryhcliu.github.io/robodexvlm/) |
| [**OmniManip: Towards General Robotic Manipulation via Object-Centric Interaction Primitives as Spatial Constraints**](https://arxiv.org/abs/2501.03841) | CVPR 2025 | 2025-01 | **计划／约束合成：** VLM 指定任务阶段和以物体为中心的交互约束，并通过重采样与渲染计划检查进行修订；数值优化和六维位姿跟踪执行选定计划；不据此声称 VLM 在执行期间持续重规划 | [项目](https://omnimanip.github.io/) |
| [**BUMBLE: Unifying Reasoning and Acting with Vision-Language Models for Building-wide Mobile Manipulation**](https://arxiv.org/abs/2410.06237) | ICRA 2025 | 2024-10 | VLM 根据开放世界 RGB-D 感知和双层记忆选择粗到细的移动操作技能，检查结果并调整跨房间、楼层的长任务序列。 | [论文](https://arxiv.org/abs/2410.06237) · [GitHub](https://github.com/UT-Austin-RobIn/BUMBLE) |
| [**ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation**](https://arxiv.org/abs/2409.01652) | arXiv | 2024-09 | **计划／约束合成：** VLM 指定任务阶段与关系关键点约束程序；关键点跟踪和数值优化以闭环方式执行这些约束，无需学习得到的动作策略；不据此声称 VLM 在执行期间持续重规划 | [GitHub](https://github.com/huangwl18/ReKep) · [项目](https://rekep-robot.github.io/) |
| [**Wonderful Team: Zero-Shot Physical Task Planning with Visual LLMs**](https://arxiv.org/abs/2407.19094) | arXiv | 2024-07 | 视觉语言智能体根据场景图像共同规划、定位并验证机器人动作；利用反馈修订动作序列 | [GitHub](https://github.com/wonderful-team-robotics/wonderful_team_robotics) |
| [**ThinkGrasp: A Vision-Language System for Strategic Part Grasping in Clutter**](https://arxiv.org/abs/2407.11298) | CoRL 2024 | 2024-07 | GPT-4o 选择遮挡物移除顺序和目标部件，并在每次抓取后根据新图像修订决策；分割与抓取模型提供从属的感知和执行工具 | [项目](https://h-freax.github.io/thinkgrasp_page/) |
| [**Commonsense Reasoning for Legged Robot Adaptation with Vision-Language Models (VLM-PC)**](https://arxiv.org/abs/2407.02666) | ICRA 2025 | 2024-07 | VLM 根据观测和交互历史选择行走、攀爬与爬行技能，组合多技能计划并重新规划；学习得到的运动控制器执行其决策 | [GitHub](https://github.com/stanford-iris-lab/vlm-pc) |
| [**Manipulate-Anything: Automating Real-World Robots using Vision-Language Models**](https://arxiv.org/abs/2406.18915) | arXiv | 2024-06 | LLM 分解子任务，VLM 根据图像生成运动、选择抓取并验证结果，反馈触发重规划；下游行为克隆不构成对主控 VLM 的后训练 | [项目](https://robot-ma.github.io/) |
| [**Closed-Loop Open-Vocabulary Mobile Manipulation with GPT-4V (COME-robot)**](https://arxiv.org/abs/2404.10220) | ICRA 2025 | 2024-04 | COME-robot 用 GPT-4V 进行视觉推理、代码动作规划、进度验证与恢复，并调用开放词汇感知和移动操作原语。 | [论文](https://arxiv.org/abs/2404.10220) |
| [**MOKA: Open-World Robotic Manipulation through Mark-Based Visual Prompting**](https://arxiv.org/abs/2403.03174) | arXiv | 2024-03 | **计划／约束合成：** VLM 从带标记图像中选择与任务相关的可供性点，以指定操作运动；上下文经验改进提示，而非更新 VLM 参数；不据此声称 VLM 在执行期间持续重规划 | [论文](https://arxiv.org/abs/2403.03174) |
| [**CoPa: General Robotic Manipulation through Spatial Constraints of Parts with Foundation Models**](https://arxiv.org/abs/2403.08248) | arXiv | 2024-03 | **计划／约束合成：** VLM 选择抓取部件，指定任务层面的空间约束和后续运动；抓取模型与数值求解器负责执行，并集成 ViLa 进行长时序任务规划；不据此声称 VLM 在执行期间持续重规划 | [项目](https://copa-2024.github.io/) |
| [**PIVOT: Iterative Visual Prompting Elicits Actionable Knowledge for VLMs**](https://arxiv.org/abs/2402.07872) | arXiv | 2024-02 | VLM 选择并迭代细化绘制在图像上的候选动作，通过视觉动作接口实现零样本导航与操作 | [项目](https://pivot-prompt.github.io/) |
| [**RoboCodeX: Multimodal Code Generation for Robotic Behavior Synthesis**](https://arxiv.org/abs/2402.16117) | ICML 2024 | 2024-02 | **计划／约束合成：** 多模态模型将图像与指令转换为以物体为中心的子任务、物理约束和机器人程序；抓取与运动规划工具实现生成的行为；不据此声称 VLM 在执行期间持续重规划 | [GitHub](https://github.com/RoboCodeX-source/RoboCodeX_code) |
| [**Look Before You Leap: Unveiling the Power of GPT-4V in Robotic Vision-Language Planning (ViLa)**](https://arxiv.org/abs/2311.17842) | arXiv | 2023-11 | GPT-4V 直接结合场景图像、目标和视觉反馈，为长时程机器人操作选择可执行步骤 | [项目](https://robot-vila.github.io/) |
| [**PaLM-E: An Embodied Multimodal Language Model**](https://arxiv.org/abs/2303.03378) | ICML 2023 | 2023-03 | 在机器人规划实验中，PaLM-E 根据步骤之间的相机反馈，向底层技能逐步下达语言指令，完成从抽屉取物、积木分类等任务。 | [项目](https://palm-e.github.io/) |

---

### 🔹 后训练

此处仅收录更新决策模型参数的工作，并明确区分 **SFT**、**蒸馏**和 **RL**；仅有相关代码，并不能证明报告结果采用了该训练方法。

| 论文／项目 | 来源 | 日期 | 训练贡献 | 资源 |
|---|---|---|---|---|
| [**When Should Robot-Use Agents Forget?**](https://arxiv.org/abs/2612.41181) | arXiv | 2026-12 | 从 Fast-RUA-4B-SFT 出发，以**在线 GRPO**训练动态场景 4B 决策模型基线，冻结视觉塔；这是研究配置，Anchor Preemption 及其跨智能体迁移本身不重新训练策略。 | [全文](https://arxiv.org/html/2612.41181) |
| [**Mixed-Initiative Hierarchical Robot Control with Procedural Memory (MIRA)**](https://arxiv.org/abs/2612.08595) | arXiv | 2026-12 | 利用多模态计划、子目标、执行判断、叙述和经验样例对 **System 2 进行 SFT**；选用 Qwen3-VL-4B 全量微调并更新视觉编码器，需与调用冻结 System 1 的编程智能体实验区分。 | [全文](https://arxiv.org/html/2612.08595) |
| [**η₀-RL Towards General Embodied Intelligence**](https://arxiv.org/abs/2612.45317) | arXiv | 2026-12 | 跨编程 harness 对 Qwen3.8-27B 的原生推理、代码与工具调用进行**仿真 RLVR**；无人工演示，并审计轨迹与环境。 | [论文](https://arxiv.org/abs/2612.45317) |
| [**PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents**](https://arxiv.org/abs/2612.45377) | arXiv | 2026-12 | 对 2B 决策 VLM 进行 **SFT**；按任务簇的代码引擎把仿真 rollout 转为多轮 Python 单元并合成恢复轮次，无前沿模型演示。 | [论文](https://arxiv.org/abs/2612.45377) |
| [**RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents**](https://arxiv.org/abs/2612.41437) | arXiv | 2026-12 | 跨异构仿真器对决策 VLM 进行**无演示在线 RL／DAGPO**，结合渐进域／前沿采样与异步多轮 rollout，无教师 SFT 冷启动。 | [论文](https://arxiv.org/abs/2612.41437) · [GitHub](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1) |
| [**LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents**](https://arxiv.org/abs/2612.34811) | arXiv | 2026-12 | 对 action-first Unified-RUA 与 omni-first Omni-RUA 对照模型，以机器人代码 rollout 和监控片段进行**联合 SFT**并闭环评测；这些训练研究配置与主方案 LiveRUA 分开，后者规划器保持冻结。 | [全文](https://arxiv.org/html/2612.34811) |
| [**AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning**](https://arxiv.org/abs/2612.31345) | arXiv | 2026-12 | **演示 SFT → 反思引导自训练（ReF²T）**，从致错轮次探索并学习针对性的错误恢复轨迹；不等同于在线 RL。 | [论文](https://arxiv.org/abs/2612.31345) · [项目](https://auro-rua.github.io/) |
| [**Native-RUA: Learning to Use Robots Beyond Action Policies**](https://arxiv.org/abs/2612.28879) | arXiv | 2026-12 | 对主控 VLM 进行**持续预训练 → SFT → 交替在线 RL 与巩固 SFT**，学习基于 RGB／状态的可执行 Python 子目标和反馈。 | [论文](https://arxiv.org/abs/2612.28879) |
| [**PEAR-Go: Learning to Use Robots Efficiently**](https://arxiv.org/abs/2612.29072) | arXiv | 2026-12 | 使用原子任务与逐轮思考额度进行 **RL**，演示的中间状态用于课程／重置支持；即便没有模仿 SFT，也不能称为无演示学习。 | [论文](https://arxiv.org/abs/2612.29072) · [GitHub](https://github.com/czg1225/PEAR-Go) |
| [**Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents**](https://arxiv.org/abs/2612.22791) | arXiv | 2026-12 | 可选 **KL 锚定贝叶斯优势加权回归（B-AWR）**利用紧凑后验遥测更新开放决策 VLM；与零训练贝叶斯控制层分开。 | [论文](https://arxiv.org/abs/2612.22791) · [GitHub](https://github.com/DataArcTech/Bayesian-RUA) |
| [**Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces**](https://arxiv.org/abs/2612.18627) | arXiv | 2026-12 | 利用整理后的成功与失败恢复仿真轨迹对主控 VLM 进行**闭环 SFT**；所报告配方无 RL 和真机训练数据。 | [论文](https://arxiv.org/abs/2612.18627) |
| [**Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent**](https://arxiv.org/abs/2612.16356) | arXiv | 2026-12 | 对 VLM 的混合推理、工具调用和语言头连续轨迹输出进行**单阶段离线 SFT**；所报告系统不含独立动作头。 | [论文](https://arxiv.org/abs/2612.16356) |
| [**PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent**](https://arxiv.org/abs/2612.17172) | arXiv | 2026-12 | 在仿真中对 27B 决策模型进行**残余上下文蒸馏 → RL**，学习带行级语义注释的代码，而非独立冗长推理轨迹。 | [论文](https://arxiv.org/abs/2612.17172) · [项目](https://dagroup-pku.github.io/PyRUA-Lean/coder/) |
| [**FlashRUA: Slow-Early, Fast-Late Robot-Use Agents via Amortized Action Queues, Quick Preemption, and Queue-Level RL**](https://arxiv.org/abs/2612.13580) | arXiv | 2026-12 | 可选本地 7B 队列规划器在仿真汉诺塔上进行**教师到 RGB 的 SFT → PAP-GRPO**；不能推广为整套操作任务的训练证据。 | [论文](https://arxiv.org/abs/2612.13580) |
| [**FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning**](https://xiyuanyang45.github.io/FlashRobo/paper/FlashRobo.pdf) | 技术报告 | 2026-12 | 在 LIBERO 与 RoboDojo 上，对 PEAR 初始化的主控 VLM 进行**长度感知、成功率门控的 GRPO／LoRA**；组内成功率足够时，更短的成功 rollout 获得更高奖励。另行训练草稿模型以支持推测解码 | [GitHub](https://github.com/xiyuanyang45/FlashRobo) · [项目](https://xiyuanyang45.github.io/FlashRobo/) |
| [**Fast-RUA: Post-Training a Real-Time Robot-Use Agent**](https://arxiv.org/abs/2612.06021) | arXiv | 2026-12 | 对主控 VLM 进行**简洁专家轨迹 SFT → 在线 GRPO**；SFT 联合训练机器人使用轨迹与通用 VQA，随后在 LIBERO 中通过多轮交互与终局任务完成奖励进行强化学习 | [GitHub](https://github.com/roboterax/Fast-RUA) · [项目](https://roboterax.github.io/Fast-RUA/) |
| [**On-Policy Distillation for Compact VLM Planners in Physical Harnesses**](https://arxiv.org/abs/2612.03077) | arXiv | 2026-12 | 对 VLM 规划器进行 **SFT → OPD**；冻结教师在学生生成的交互历史上提供下一词元分布监督；感知、运动与 VLA 工具保持固定 | [论文](https://arxiv.org/abs/2612.03077) |
| [**InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning**](https://arxiv.org/abs/2612.04415) | arXiv | 2026-12 | 对高层 VLM 进行**轮次级 RL**；仅训练时使用的世界状态验证器，对固定符号技能、VLA 或 WAM 工具执行前后的规划提供奖励 | [项目](https://insync-robotics.github.io/) |
| [**Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning**](https://arxiv.org/abs/2612.02557) | arXiv | 2026-12 | 对依据图像和机器人状态生成末端指令的 VLM 进行**仿真 RL**，使用进度奖励、树结构课程和上下文退火；4B 版本利用 27B 模型进行**轨迹蒸馏 SFT → RL** | [论文](https://arxiv.org/abs/2612.02557) |
| [**SenseNova-RoboRSI**](https://huggingface.co/blog/sensenova/roborsi) | 作者报告 | 2026-11* | 利用交互监督与 VLA 演示进行**模型后训练／协同演化**；不能将 RSI 等同于 RL | [GitHub](https://github.com/OpenSenseNova/SenseNova-RoboRSI) · [报告](https://huggingface.co/blog/sensenova/roborsi) |
| [**RoMA: VLM as Universal Robot Policy via Environment Scaling**](https://arxiv.org/abs/2611.41797) | arXiv | 2026-11 | **SFT + RL**；合成可验证仿真环境；通过显式原语动作进行闭环推理 | [项目](https://vlm-as-policy.github.io/RoMA/) |
| [**RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation**](https://arxiv.org/abs/2611.32016) | arXiv | 2026-11 | **SFT → 多轮 GRPO**；先学习教师演示，再在 LiteHarness 中使用结果奖励进行交互学习 | [GitHub](https://github.com/aim-uofa/RoboHarness-RL) |
| [**Training Reasoning Models in Simulation to Natively Use Real Robots (PEAR)**](https://arxiv.org/abs/2611.18562) | arXiv | 2026-11 | **Robot-use RL**；此后训练阶段无需演示，推理模型生成末端执行器位姿 | [GitHub](https://github.com/mit-han-lab/pear) |
| [**ORA v0.1 + PEAR**](https://github.com/fast-rua/ORA#whats-new) | 项目报告 | 2026-11 | 在 ORA 上使用 PEAR 的**训练集成**；属于 ORA 的一种配置，并非独立论文或新的 RL 算法 | [GitHub](https://github.com/fast-rua/ORA) |
| [**HITCH: Teaching a Vision-Language Model to Operate a Humanoid through a Whole-Body Harness**](https://arxiv.org/abs/2611.08039) | arXiv | 2026-11 | 利用五项基础任务的教师轨迹，对控制 VLM 进行 **SFT／教师轨迹蒸馏**；学习得到的跟踪器执行其全身指令 | [项目](https://hitch.axell.top/) |
| [**RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling**](https://arxiv.org/abs/2611.40946) | arXiv | 2026-11 | 对本地 9B VLM 规划器进行 **SFT → 延迟对齐 DAgger → 成功轨迹微调**；在学生决策时刻暂停其交互历史并收集教师标签，视觉编码器保持冻结 | [论文](https://arxiv.org/abs/2611.40946) |
| [**EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL**](https://arxiv.org/abs/2611.26196) | arXiv | 2026-11 | 对 9B VLM 进行**黑盒教师轨迹蒸馏／SFT → 在线组相对 RL**，同时更新视觉和语言组件；成功奖励惩罚学生生成代码回合中的运行时错误 | [论文](https://arxiv.org/abs/2611.26196) |
| [**RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments**](https://arxiv.org/abs/2611.31002) | arXiv | 2026-11 | 使用约 1.7 万条教师多轮交互轨迹，对在仿真中观察并执行动作的编程智能体进行**全参数监督微调**。 | [GitHub](https://github.com/Einsia/RoboUniverse-10K) |
| [**HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World**](https://arxiv.org/abs/2610.23479) | arXiv | 2026-10 | 共享 API 支持跨环境汇总交互轨迹，对 HexaRUA-27B 进行 **SFT → RL**；训练结果见 v4，不限于原始薄 harness 研究。 | [论文](https://arxiv.org/abs/2610.23479) · [GitHub](https://github.com/HexaFuture/HexaShell) |
| [**CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic**](https://arxiv.org/abs/2610.40799) | arXiv | 2026-10 | **SFT → 多轮 RL**；仅在训练时使用的物理 critic 利用仿真器特权状态为每次请求分配信用 | [项目](https://waltstephen.github.io/captain/) |
| [**AgenticRoboRL: Bringing Coding-Agent Post-Training to Agentic Robotics**](https://arxiv.org/abs/2610.28589) | arXiv | 2026-10 | 跨 VLA 技能与代码生成 harness 对规划器进行 **SFT → 多轮 RL**；执行组件保持固定 | [GitHub](https://github.com/xinxinliu-ai/AgenticRoboRL) · [项目](https://xinxinliu-ai.github.io/AgenticRoboRL/) |
| [**Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens (PyRUA-Lean)**](https://arxiv.org/abs/2610.01939) | arXiv | 2026-10 | 对 PyRUA-Lean Coder v0.1-4B 进行 **GRPO** 训练；已验证的训练配置包含原语和 VLA 工具，不能据此前沿模型的无 VLA 实验推断该小模型也具备无 VLA 能力 | [论文](https://arxiv.org/abs/2610.01939) · [GitHub](https://github.com/DAGroup-PKU/PyRUA-Lean) |
| [**Replan for Error Recovery: Training Embodied VLMs through Verifiable Interaction with Action-Grouped Turn-GSPO**](https://arxiv.org/abs/2610.27003) | arXiv | 2026-10 | 对 ERR-VLM 进行 **SFT → 在线 RL（AGT-GSPO）**；VLM 选择有视觉定位的语义动作，并根据进度／错误反馈重规划，采用按动作分组的优势估计 | [论文](https://arxiv.org/abs/2610.27003) |
| [**Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics (ZAP)**](https://arxiv.org/abs/2610.35817) | arXiv | 2026-10 | 利用**自身生成的成功轨迹进行 SFT → 多轮 GRPO**；短程 GRPO 预热与前缀树搜索提供成功轨迹，随后使用稠密任务进度奖励进行仿真训练；无需前沿教师模型或真实机器人训练数据 | [论文](https://arxiv.org/abs/2610.35817) |
| [**RACaP: Agentic Reasoning, Acting, and Coding as Policies for Evolvable Robot Learning**](https://arxiv.org/abs/2609.29394) | arXiv | 2026-09 | 通过**拒绝采样 SFT／蒸馏**将运行时 ReAct 决策迁入 Qwen3-VL-8B；与代码／API 和记忆演化分开。 | [论文](https://arxiv.org/abs/2609.29394) |
| [**World Action Agent: Harnessing VLMs for Robot Manipulation via World Action Rehearsal**](https://arxiv.org/abs/2609.29964) | arXiv | 2026-09 | 使用成功轨迹与经审核的恢复工具调用，对主控 VLM 进行 **SFT／轨迹蒸馏**；视觉工作空间与辅助智能体保持固定 | [论文](https://arxiv.org/abs/2609.29964) |
| [**RoboHarness: Minimal Coding Harness, General Robot Agents**](https://arxiv.org/abs/2610.14018) | arXiv | 2026-09 | 利用跨机器人形态／工具集的交互轨迹对 RoboCoder-27B 进行 **SFT**，并开展模型与 harness 迭代协同训练；训练实验见 v3 | [论文](https://arxiv.org/abs/2610.14018) · [GitHub](https://github.com/BinceQu/RoboHarness) |
| [**Show-Harness: Just a VLM Agent Can Play Robots**](https://arxiv.org/abs/2609.10522) | arXiv | 2026-09 | 使用 GUMI 演示进行 **SFT／LoRA**；小型 VLM 直接选择语义动作词元，由固定解释器映射为机器人运动 | [GitHub](https://github.com/showlab/Show-Harness) |
| [**Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation**](https://arxiv.org/abs/2609.29389) | arXiv | 2026-09 | 通过**教师轨迹蒸馏进行 SFT／LoRA**，使 Qwen3.5-9B 学习机器人工具调用；视觉编码器保持冻结，不引入独立动作头 | [项目](https://robo-harness.github.io/k1/) · [GitHub](https://github.com/Robo-Harness/k1) |
| [**R³: Training Robots to Reason in Natural Language via Reinforcement Learning**](https://arxiv.org/abs/2608.26053) | arXiv | 2026-08 | 从离线动作数据进行**推理轨迹 SFT + 单步规则评分 RL**；VLM 生成推理和短时程指令，交由固定低层策略执行；是否采用 SFT 初始化取决于任务 | [项目](https://robotic-reasoner.github.io/) |
| [**Guava: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness**](https://arxiv.org/abs/2606.18363) | arXiv | 2026-06 | **教师轨迹蒸馏／SFT → GRPO**；利用仿真成功奖励优化主控 VLM；正文报告了两个长时序任务上的 RL 实验，而非全部评测均使用 RL | [GitHub](https://github.com/hdacnw/guava-release) · [项目](https://guava-harness.github.io/) |
| [**Foresight: Iterative Reasoning About Clues that Matter for Navigation**](https://arxiv.org/abs/2606.12550) | arXiv | 2026-06 | 对兼任规划器与评判器的 VLM 进行 **SFT → 使用人类偏好奖励模型的 RL**，学习无地图导航的迭代计划修订；VLM 决定由下游策略执行的运动计划 | [论文](https://arxiv.org/abs/2606.12550) |
| [**DreamPlan: Efficient Reinforcement Fine-Tuning of Vision-Language Planners via Video World Models**](https://arxiv.org/abs/2603.16860) | arXiv | 2026-03 | 对选择抓取／放置图像关键点的 VLM 进行 **ORPO 偏好微调**；视频世界模型预测候选动作的结果，由 VLM 评判器构造训练偏好 | [论文](https://arxiv.org/abs/2603.16860) |
| [**Reinforced Embodied Planning with Verifiable Reward for Real-World Robotic Manipulation (REVER / RoboFarseer)**](https://arxiv.org/abs/2509.25852) | arXiv | 2025-09 | 利用构建的标注数据，以可验证的技能序列匹配和完成标签奖励，对规划 VLM 进行 **GRPO**；不属于在线多轮机器人 RL | [论文](https://arxiv.org/abs/2509.25852) |
| [**Robot-R1: Reinforcement Learning for Enhanced Embodied Reasoning in Robotics**](https://arxiv.org/abs/2506.00070) | NeurIPS 2025 | 2025-05 | 使用从演示构建的航点、状态和运动多项选择问答奖励进行 **GRPO**；训练后的 VLM 直接生成动作以完成仿真闭环操作，训练过程不涉及在线机器人 RL | [论文](https://arxiv.org/abs/2506.00070) |
| [**Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models**](https://arxiv.org/abs/2502.19417) | arXiv | 2025-02 | 使用合成指令／反馈样例对高层 VLM 进行 **SFT**；它理解观测与用户干预，再向低层 π0 策略下达子任务指令 | [项目](https://www.pi.website/research/hirobot) |
| [**RoboCodeX: Multimodal Code Generation for Robotic Behavior Synthesis**](https://arxiv.org/abs/2402.16117) | ICML 2024 | 2024-02 | **计划／约束合成：** 多模态预训练后，利用筛选出的成功机器人程序进行**迭代 SFT**；更新的是生成机器人行为的模型，而非下游动作策略 | [GitHub](https://github.com/RoboCodeX-source/RoboCodeX_code) |
| [**PaLM-E: An Embodied Multimodal Language Model**](https://arxiv.org/abs/2303.03378) | ICML 2023 | 2023-03 | 通过**多任务监督训练**，利用机器人分步计划及视觉、语言数据适配预训练组件，使规划模型能根据机器人观测生成下一条语言指令。 | [项目](https://palm-e.github.io/) |

---

## 🧪 基准与评测

以下资源用于评测所列智能体，不作为额外的方法条目计数。上方收录数量仅统计 Harnesses 与后训练两张表，并对跨表工作去重。

### 面向智能体的基准与评测协议

| 基准 | 需要关注的内容 | 资源 |
|---|---|---|
| **Embodied First Exam (EFE)** | 编程智能体可选择直接控制、代码或策略训练；区分仅传感器 Standard、持续运行 Realtime 与特权／可重置设置，固定套件及核心任务版本，避免混用更新中的统计。 | [论文](https://arxiv.org/abs/2611.12177) · [GitHub](https://github.com/mll-lab-nu/embodied-first-exam) |
| **RUABench** | 73 种动态配置、四种本体和四种时间模式将推理延迟与物理时间关联；报告实时系数、非阻塞控制及 v2 新增模型评测。 | [论文](https://arxiv.org/abs/2612.25287) · [GitHub](https://github.com/RLinf/RUABench) |
| **WEDex** | 真实双手灵巧操作，统一三相机／工具接口并由人按步骤评分；区分重复试验可靠性、部分进度、成功率与推理强度设置。 | [论文](https://arxiv.org/abs/2612.40532) · [GitHub](https://github.com/worldEngineDev/WEDex-Harness) |
| **RoboMite** | 17 套多轮任务测试交互历史、偶然信息、证据推理和模式归纳；区分视觉定位与特权位姿基线，以及单轮和整序列成功率。 | [论文](https://arxiv.org/abs/2611.37041) |
| **VABAR** | 六类工业／医疗／基础设施操作，包含结构化几何与位姿变化、Newton 仿真和程序参考技能；报告难度和外部验证结果。 | [论文](https://arxiv.org/abs/2611.06881) |
| **RoboCommons** | 跨操作框架通过语言生成并验证任务；区分任务创作／验证器质量和被测策略成功率，固定持续扩展的任务库版本。 | [论文](https://arxiv.org/abs/2612.12064) |
| **Inspect Robots** | 可复用物理智能体评测基础设施，覆盖任务设置、终止、轨迹与评分器；需单独报告测试定义和评判器信息权限。 | [论文](https://arxiv.org/abs/2610.06306) · [GitHub](https://github.com/robocurve/inspect-robots) |
| **RoboLab-Dex** | ProDigi 将 RoboLab-120 更换为双手灵巧机器人；不可直接视作与原始单臂平行夹爪设置完全相同的基准。 | [论文](https://arxiv.org/abs/2612.41434) |
| **RoboWild: Can Frontier Models Generalize to Robot Use in the Wild?** | 覆盖 38 个场景、四种机器人形态的 341 项任务；区分 239 个独立任务设置与 102 项跨形态任务。默认采用仅 RGB 的 ReAct 协议，另提供编程智能体协议；需报告工具配置、运动规划及推理时是否暂停仿真 | [项目](https://robowild.xlang.ai/) · [GitHub](https://github.com/xlang-ai/RoboWild) |
| **RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents** | 五档难度共 100 个关卡，符号解需在 Isaac Sim 中物理回放验证；视觉移动操作考察线索搜索、记忆、跨房间依赖与不可逆错误。区分所有模型测试的 20 关子集与部分模型测试的完整套件 | [论文](https://arxiv.org/abs/2612.02012) · [项目](https://fudancvl.github.io/robotics/roboescape/) · [GitHub](https://github.com/FudanCVL/roboescape) |
| **RoboUniverse-Verified** | 500 项经专家验证的留出任务，包括 200 项单臂与 300 项双臂任务。使用相机／本体感知工具，隐藏状态与验证器，单次尝试且不能重置或查询中间得分；需与 RoboUniverse-10K 训练集合区分 | [论文](https://arxiv.org/abs/2611.31002) · [项目](https://lab.einsia.ai/robo-universe/index.html) · [GitHub](https://github.com/Einsia/RoboUniverse-10K) |
| **RoboWorld（Gym-Anything for Robotics）** | 25 种仿真，包含 25 个测试环境与 175 个训练环境，覆盖布料、液体等任务相关物理过程；区分仅相机／本体感知的智能体与使用特权状态的学习设置，以及部分奖励与任务成功率 | [论文](https://arxiv.org/abs/2610.40565) · [项目](https://gym-anything.github.io/robotics/) · [GitHub](https://github.com/gym-anything/robotics) |
| **RoboDojo** | 智能体协议、长程行为、记忆与精度；进度得分与成功率的区别 | [GitHub](https://github.com/RoboDojo-Benchmark/RoboDojo) |
| **RoboLab** | 跨任务评测与具体任务子集 | [GitHub](https://github.com/NVlabs/RoboLab) |
| **CaP-Bench** | API 抽象层级、单／多轮执行与感知 grounding | [项目](https://capgym.github.io/) |

### 智能体使用的通用操作基准

| 基准 | 需要关注的内容 | 资源 |
|---|---|---|
| **LIBERO / LIBERO-Pro** | 任务套件、指令／布局扰动、训练重叠与 rollout 数量 | [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO) · [LIBERO-Pro](https://github.com/Zxy-MLlab/LIBERO-PRO) |
| **RoboTwin 2.0** | 单／双臂配置及从干净场景到随机化场景的评测 | [GitHub](https://github.com/RoboTwin-Platform/RoboTwin) |
| **RoboCasa365** | 家庭操作与场景／任务泛化 | [GitHub](https://github.com/robocasa/robocasa) |

为公平比较，应记录**模型／版本、工具模型、特权信息、训练任务、测试划分、重试／重置预算、仿真步数预算、实际耗时、token 成本与成功定义**。“零样本”可能针对任务、机器人形态或领域，需要明确说明。对于后训练，优先比较同一论文中设置一致的 **基础模型 → SFT → RL**。

---

## 🌍 环境合成

以下工作面向 VLM 主导的机器人智能体构建可执行物理环境，包括场景、任务指令与结果检查。此基础设施索引独立于控制／后训练条目计数；仅合成环境并不代表对决策 VLM 进行了后训练。同一工作也可出现在方法表或基准表中。

| 工作 | 日期 | 合成与验证方式 | 与机器人使用智能体的关系 | 资源 |
|---|---|---|---|---|
| **RUA-RSI** | 2026-12 | 从任务初始图像构建物理沙箱及扰动副本，用于动作预演和失败修复。 | 预演所得程序性经验转入真机智能体的 harness，非主控 VLM 参数训练。 | [论文](https://arxiv.org/abs/2612.43061) |
| **CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation** | 2026-12 | 视觉编程智能体构建物理场景，学习渲染器将物理代理视频转为逼真观测。 | 同一固定智能体策略在真机任务中复用仿真试次记录；渲染器训练不同于决策 VLM 后训练。 | [论文](https://arxiv.org/abs/2612.34071) |
| **Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution** | 2026-12 | 机器人视频与已知几何初始化标定孪生，结合接触仿真、硬件压力测试和真机反馈标定。 | 为编程智能体规则演化提供练习和验证环境；区分孪生逼真度、冻结策略测试和规则迁移。 | [论文](https://arxiv.org/abs/2612.26114) |
| **RoboCommons** | 2026-12 | 语言请求经任务创作、逻辑检查和仿真验证转成框架原生可执行任务。 | 扩充评测环境；任务创作智能体属于基础设施，不计作额外主控机器人方法。 | [论文](https://arxiv.org/abs/2612.12064) |
| **RoboEscape** | 2026-12 | 从目标反向构造，组合可复用机制与依赖关系；通过符号搜索、容量检查、审查和 Isaac Sim 参考控制器执行筛选房间 | 生成包含隐藏线索、干扰项与不可逆动作的长程评测关卡；接纳关卡均有已物理执行的参考解 | [论文](https://arxiv.org/abs/2612.02012) · [GitHub](https://github.com/FudanCVL/roboescape) |
| **RoMA: VLM as Universal Robot Policy via Environment Scaling** | 2026-11 | 视觉编程智能体合成 5,000 个 SAPIEN 程序，包含初始场景、指令、目标状态、成功检查与近似失败反例；仿真测量与渲染反馈指导修订 | 直接使用合成环境对主控 VLM 进行 SFT 与 GRPO，研究环境规模与向未见仿真器、真实机器人的迁移 | [论文](https://arxiv.org/abs/2611.41797) · [项目](https://vlm-as-policy.github.io/RoMA/) |
| **RoboUniverse-10K** | 2026-11 | 从真实机器人视频构建 10,807 个 Isaac Sim 环境，包含场景、参考控制器和验证器；独立 QA 检查源视频一致性、重置／回放及误判成功／失败 | 兼容 Harbor 的隔离环境支持视觉编程智能体交互；已展示利用教师轨迹对主控模型进行 SFT。支持 RL 的基础设施不代表已报告 RL 训练 | [论文](https://arxiv.org/abs/2611.31002) · [GitHub](https://github.com/Einsia/RoboUniverse-10K) |
| **Gym-Anything for Robotics: Scaling Physical Simulations with Digital Agents** | 2026-10 | 编程智能体实现场景与任务相关物理过程；独立构建／审计循环检查物理证据、可解性、验证器、奖励及合法动作对仿真的利用漏洞 | 生成 RoboWorld，用于视觉编程智能体评测与上下文改进；代码策略生成的示范也用于训练下游 VLA，应与主控 VLM 后训练区分 | [论文](https://arxiv.org/abs/2610.40565) · [GitHub](https://github.com/gym-anything/robotics) |

**相关基础工作（范围更宽）：** [RoboGen](https://proceedings.mlr.press/v235/wang24cc.html)、[GenSim2](https://gensim2.github.io/) 与 [AnyTask](https://anytask.rai-inst.com/) 为下游策略学习生成机器人任务、场景、监督或示范，提供了可借鉴的合成方法，但不能仅据此认定其训练了作为机器人主要控制主体的 VLM。[RoboCodeVerse](https://arxiv.org/abs/2612.10470) 等仅生成资产的工作提供物体，而非完整的机器人使用任务。

**相关机器人开发方向：** [Cléo](https://arxiv.org/abs/2612.07934) 构建环境、生成数据并训练部署策略；[CodeScaff](https://arxiv.org/abs/2612.16912) 将程序作为 RL 教师脚手架，再训练视觉运动学生。它们与本方向相关，但下游策略训练本身不构成主控 VLM 后训练，未计入主表覆盖数。

---

## 📄 许可

原创整理文字与插图采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可，详见 [LICENSE](LICENSE)。此许可不适用于链接指向的第三方材料。
