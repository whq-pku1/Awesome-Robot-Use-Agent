# Awesome Robot-Use Agent

<p align="center">
  <img src="assets/overview.svg" width="100%" alt="VLM 通过 harness 和可选工具模型控制机器人；机器人交互经验用于模型后训练。">
</p>

<p align="center"><strong>用视觉语言模型作为智能体控制机器人</strong></p>

本项目关注一类**机器人使用智能体（Robot-Use Agent，RUA）**：由**视觉语言模型（VLM）决定机器人如何行动**。例如，夹爪闭合后，模型可以查看腕部相机画面，决定抬起物体还是换个位置重新抓取。我们也收录开发阶段的主控方式：模型根据执行时的视觉反馈编写、测试和修正机器人程序，随后将程序部署到机器人上。

VLM 可以给出位姿或运动原语、编写代码，也可以把具体步骤交给 VLA 策略、世界动作模型、感知模型或运动规划器。两张方法表分别关注连接模型决策与机器人执行的 **Harness**，以及利用机器人经验改进决策模型的**后训练**。后续章节整理智能体评测基准，以及用于训练或评测的环境合成方法。

欢迎贡献和推荐论文！

**最近整理：** 2026-12-10 · **收录范围：** 77 项独立控制／后训练工作／项目 · [English](README.md)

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

**不纳入主列表：** 不涉及 VLM 主导机器人控制的独立视觉问答、空间理解、奖励建模或数据标注；没有 VLM 主导决策循环的常规端到端 VLA/WAM 策略；GUI 智能体与游戏。

本列表是精选汇总，并非穷尽文献的系统综述或跨论文排行榜。

---

## 📚 精选论文

### 🔹 Harnesses

| 论文／项目 | 来源 | 日期 | Harness 贡献／执行工具 | 资源 |
|---|---|---|---|---|
| [**StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents**](https://arxiv.org/abs/2612.37232) | arXiv | 2026-12 | 全双工模型接收机械臂实时画面与语音更正，在机械臂运动过程中给出目标位置；可达性控制器保留同一段运动仍能完成的最可能请求集合。在仿真 Fetch 机械臂上评测，其分离定律在七种机械臂上验证 | [GitHub](https://github.com/mikamikasuki/StreamingRUA) |
| [**FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning**](https://xiyuanyang45.github.io/FlashRobo/paper/FlashRobo.pdf) | 技术报告 | 2026-12 | 沿用 PEAR 式视觉闭环，VLM 推理后输出末端位姿与夹爪指令，由逆运动学执行；结合自身 rollout 训练的 DFlash2、NVFP4 量化与双 GPU 解码 megakernel 加速推理。仿真成功率使用 BF16 模型，速度通过 2× B300 上的回合回放测量 | [GitHub](https://github.com/xiyuanyang45/FlashRobo) · [项目](https://xiyuanyang45.github.io/FlashRobo/) |
| [**Fast-RUA: Post-Training a Real-Time Robot-Use Agent**](https://arxiv.org/abs/2612.06021) | arXiv | 2026-12 | VLM 根据相机画面与执行反馈，通过持久 Python 会话选择感知与运动调用；专用 3D 定位与测量工具减轻空间计算负担；智能体决策延迟低于一秒，物理运动由机器人控制器执行 | [GitHub](https://github.com/roboterax/Fast-RUA) · [项目](https://roboterax.github.io/Fast-RUA/) |
| [**Robots Should Not Start Over (SnowBall)**](https://arxiv.org/abs/2612.05284) | arXiv | 2026-12 | 冻结的执行 VLM 结合预览反馈选择末端位姿、夹爪目标和观测时机；记忆智能体积累带条件的案例与证据，不更新模型参数 | [论文](https://arxiv.org/abs/2612.05284) |
| [**Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents**](https://arxiv.org/abs/2612.13193) | arXiv | 2026-12 | 智能体根据执行反馈修订指令和工具，将感知、运动与失败恢复流程整理成可跨任务调用的技能。适配新任务时更新策略说明，模型权重保持固定。 | [全文](https://arxiv.org/html/2612.13193v1) |
| [**Kinex: One Self-Improving Agent for Every Robot**](https://arxiv.org/abs/2612.12448) | arXiv | 2026-12 | 视觉智能体查看相机画面，通过异步 Python 程序操作 ROS 2 设备。它可以生成独立执行的任务程序，也可以积累由智能体在运行时选择的技能。 | [全文](https://arxiv.org/html/2612.12448v1) |
| [**CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation**](https://arxiv.org/abs/2611.40563) | arXiv | 2026-11 | 自适应执行监控、保留状态的控制交接，以及跨试次复用经验与工具 | [论文](https://arxiv.org/abs/2611.40563) |
| [**PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents**](https://arxiv.org/abs/2611.33144) | arXiv | 2026-11 | **开发阶段 VLM 主控：** 编程智能体借助观测与执行反馈发现、验证和改进双手灵巧操作程序；部署时运行冻结程序，无需在线模型调用；不属于模型参数后训练 | [论文](https://arxiv.org/abs/2611.33144) |
| [**RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation**](https://arxiv.org/abs/2611.32016) | arXiv | 2026-11 | LiteHarness：结合紧凑分层记忆的感知／规划／控制工具 | [GitHub](https://github.com/aim-uofa/RoboHarness-RL) · [项目](https://aim-uofa.github.io/RoboHarness-RL/) |
| [**PyRUA-REAL: Robot Exploration and Adaptive Learning through RSI in the Real World**](https://arxiv.org/abs/2611.06768) | arXiv | 2026-11 | **开发阶段主控与在线辅助：** VLM 从物理交互中改进程序；冻结程序独立部署，网线插入则保留阶段间模型视觉判断与决策，并包含人工复核；两类结果需区分 | [论文](https://arxiv.org/abs/2611.06768) |
| [**SenseNova-RoboRSI**](https://github.com/OpenSenseNova/SenseNova-RoboRSI) | 项目／作者报告 | 2026-11* | 模型与 harness 协同演化，融合代码策略和 VLA 工具 | [GitHub](https://github.com/OpenSenseNova/SenseNova-RoboRSI) · [报告](https://huggingface.co/blog/sensenova/roborsi) |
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
| [**CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic**](https://arxiv.org/abs/2610.40799) | arXiv | 2026-10 | 低层感知、几何、带保护的运动与执行回执；无需 VLA 技能 | [项目](https://waltstephen.github.io/captain/) |
| [**ORA: Open Robot-Use Agents**](https://github.com/fast-rua/ORA) | 项目 | 2026-10 | 工具／代码运行时；使用 SAM 3、Contact-GraspNet 和 cuRobo 工具；无需 VLA。10 月发布预览版，11 月发布 v0.1 | [GitHub](https://github.com/fast-rua/ORA) · [文档](https://fastrua.ai/ora/docs/) |
| [**PyRUA-Lean: Fewer Tokens, Better Action**](https://arxiv.org/abs/2610.01939) | arXiv | 2026-10 | Python 代码单元组合原语，支持局部检查／重试与选择性观测；部分配置使用 VLA 工具 | [论文](https://arxiv.org/abs/2610.01939) |
| [**CLARO: Clutter Aware Robot Orchestrator for Open-Vocabulary Grasping using VLM Agents**](https://arxiv.org/abs/2610.24016) | arXiv | 2026-10 | VLM 借助记忆主导抓取／推动规划与失败恢复；检测、分割和六自由度抓取模型为杂乱场景提供执行工具 | [论文](https://arxiv.org/abs/2610.24016) |
| [**EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence**](https://arxiv.org/abs/2610.18867) | arXiv | 2026-10 | VLM 编程智能体查看相机图像，并根据反馈编写、执行和修订机器人程序；仿真 Playground 经验积累为供新场景使用的 Skills 和 Lessons，不更新权重 | [GitHub](https://github.com/Einsia/EmbodiedEvo) · [项目](https://lab.einsia.ai/embodiedevo/) |
| [**From VLM Planners to Robotic Agents: Self-Evolving Harnesses for History-Dependent Manipulation (SERA)**](https://arxiv.org/abs/2610.29560) | arXiv | 2026-10 | VLM 根据近期图像、任务历史和执行反馈，为固定 VLA 执行器选择指令；基于交互轨迹的自演化修订上下文与规划规则，而非 VLM 权重 | [论文](https://arxiv.org/abs/2610.29560) |
| [**ChunkAct: Action Chunking for Agentic Robotics**](https://arxiv.org/abs/2610.18874) | arXiv | 2026-10 | 将记忆编译为由感知、解析运动和冻结 VLA 调用组成的可复用动作块；视觉规划器选择动作块，并通过重新观察、重新定位或选择替代动作处理带类型的失败反馈；不更新权重 | [论文](https://arxiv.org/abs/2610.18874) |
| [**Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics (ZAP)**](https://arxiv.org/abs/2610.35817) | arXiv | 2026-10 | VLM 通过仿真与真实机器人共享的工具接口直接选择末端位姿；视觉观测和执行反馈指导后续运动，无需学习得到的动作策略或抓取生成器 | [论文](https://arxiv.org/abs/2610.35817) |
| [**OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies**](https://arxiv.org/abs/2610.02459) | arXiv | 2026-10 | 视觉编程智能体通过机器人原生接口按需获取相机画面，编写测量与运动代码，再根据腕部相机图像和夹爪反馈检查抓取结果或重试。 | [全文](https://arxiv.org/html/2610.02459v1) |
| [**RoboICL: Embodied In-Context Learning with GPT-6 Astra**](https://arxiv.org/abs/2609.34261) | arXiv | 2026-09 | 演示上下文与锚定交互记忆；无需机器人专用参数更新或学习得到的 VLA | [GitHub](https://github.com/Mosi-AI/RoboICL) |
| [**World Action Agent: Harnessing VLMs for Robot Manipulation via World Action Rehearsal**](https://arxiv.org/abs/2609.29964) | arXiv | 2026-09 | 主 VLM 通过以接触位置为中心的视图、可编辑动作预演和视觉纠偏操控原语；Imagination 与 Skill 智能体提供工具支持 | [论文](https://arxiv.org/abs/2609.29964) |
| [**RoboHarness: Minimal Coding Harness, General Robot Agents**](https://arxiv.org/abs/2610.14018) | arXiv | 2026-09 | VLM 编程智能体读取视觉观测、编辑工作空间中的工具，并通过最小关节级接口监督异步机器人程序 | [论文](https://arxiv.org/abs/2610.14018) |
| [**Show-Harness: Just a VLM Agent Can Play Robots**](https://arxiv.org/abs/2609.10522) | arXiv | 2026-09 | VLM 根据视觉观测选择细粒度语义动作；机器人形态专用的确定性解释器负责执行，GUMI 用于收集演示 | [GitHub](https://github.com/showlab/Show-Harness) |
| [**Agent as Policy for Robotic Manipulation**](https://arxiv.org/abs/2609.12541) | arXiv | 2026-09 | 视觉编程智能体在整个执行过程中控制真实机器人：检查图像、编写程序、下达运动指令，并根据物理反馈修订行为 | [论文](https://arxiv.org/abs/2609.12541) |
| [**Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation**](https://arxiv.org/abs/2609.29389) | arXiv | 2026-09 | VLM 借助标定深度、持久锚点、几何测量和抓取候选选择感知与运动工具，并依据执行回执决定下一步动作 | [项目](https://robo-harness.github.io/k1/) · [GitHub](https://github.com/Robo-Harness/k1) |
| [**Transferring the Intelligence of VLMs to Robotic Control (RoboDawn)**](https://arxiv.org/abs/2609.22966) | arXiv | 2026-09 | 冻结 VLM 根据视觉观测与上下文演示选择离散平移、旋转和夹爪动作；确定性接口执行这些动作，无需模型微调 | [项目](https://robodawn.top/) · [GitHub](https://github.com/Hugo-AGI/RoboDawn) |
| [**RoboHarn-Evo: Evolving Hierarchical Physical Knowledge for Self-Improving Robotic Manipulation**](https://arxiv.org/abs/2609.37583) | arXiv | 2026-09 | VLM 选择任务策略与相对物体的动作策略，再调用抓取、放置和接触工具；物理反馈推动跨回合任务／动作知识演化，不更新 VLM 参数 | [论文](https://arxiv.org/abs/2609.37583) |
| [**An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond (RoboProbe)**](https://arxiv.org/abs/2609.24170) | arXiv | 2026-09 | 在末端控制设置中，VLM 根据 RGB 图像、任务指令和实测机器人状态选择运动目标，执行接口校验指令并规划运动。 | [项目](https://roboprobe.org/) |
| [**VLCP: Vision Language Control Policy Closed-Loop Code Replanning for Robot Manipulation**](https://arxiv.org/abs/2608.16978) | arXiv | 2026-08 | 冻结 VLM 根据多视角 RGB、本体感知和状态变化反复改写 Python 控制代码；跨回合积累可复用控制模块 | [论文](https://arxiv.org/abs/2608.16978) |
| [**Teach and Grow: An Agent-Centered Architecture for General Robot Learning**](https://arxiv.org/abs/2608.17209) | arXiv | 2026-08 | 冻结 VLM 从演示提炼 SkillBlocks，对工具进行落地与组合，检查实际效果并修复执行；学习更新显式技能与记忆，而非 VLM 参数 | [项目](https://tgl.changnie.top/) |
| [**Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents**](https://arxiv.org/abs/2607.08448) | arXiv | 2026-07 | 将冻结 VLA 作为可重试的接触密集操作原语，与解析原语和记忆结合 | [文档](https://rpent.readthedocs.io/en/latest/rst_source/awesome_works/harnessvla.html) |
| [**VIA: Visual Interface Agent for Robot Control**](https://arxiv.org/abs/2607.11119) | arXiv | 2026-07 | 现成视觉智能体在交互工作空间中查询像素并设置虚拟末端执行器位姿，控制操作与导航；无需机器人训练 | [论文](https://arxiv.org/abs/2607.11119) |
| [**ASPIRE: Agentic /Skills Discovery for Robotics**](https://arxiv.org/abs/2607.00272) | arXiv | 2026-06 | **程序开发与交互式执行：** VLM 根据多模态轨迹搜索、调试程序并积累技能；LIBERO-Pro／Robosuite 主要评测预先生成的程序，BEHAVIOR-1K 则依据当前轨迹逐块生成控制代码 | [论文](https://arxiv.org/abs/2607.00272) |
| [**Guava: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness**](https://arxiv.org/abs/2606.18363) | arXiv | 2026-06 | 研究迭代反馈、语义动作抽象与多模态观测 | [GitHub](https://github.com/hdacnw/guava-release) · [项目](https://guava-harness.github.io/) |
| [**Playful Agentic Robot Learning (RATs)**](https://arxiv.org/abs/2606.19419) | arXiv | 2026-06 | 视觉规划与验证指导自主机器人代码探索；测试时智能体组合冻结技能库并恢复失败，无需微调模型 | [项目](https://playful-rats.github.io/) |
| [**Sequential Planning via Anchored Robotic Keypoints (SPARK)**](https://arxiv.org/abs/2606.30613) | arXiv | 2026-06 | VLM 将标注图像与指令转换为固定技能上的带类型行为树；运行时关键点定位与局部检查支持执行，局部恢复耗尽后重新规划；无需模型微调 | [论文](https://arxiv.org/abs/2606.30613) |
| [**Foresight: Iterative Reasoning About Clues that Matter for Navigation**](https://arxiv.org/abs/2606.12550) | arXiv | 2026-06 | VLM 根据相机视图与语言目标提出并评判图像空间运动计划；轻量下游策略将修订后的计划转换为可执行的导航轨迹 | [论文](https://arxiv.org/abs/2606.12550) |
| [**Towards Long-horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models (VLAs-as-Tools)**](https://arxiv.org/abs/2605.13119) | arXiv | 2026-05 | VLM 负责全局规划、工具选择与失败恢复；VLA 工具执行有界的局部子任务，并提供事件触发的进度反馈。TAPT 训练 VLA 工具，而非主控 VLM | [论文](https://arxiv.org/abs/2605.13119) |
| [**CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation**](https://arxiv.org/abs/2603.22435) | ICML 2026 | 2026-03 | **仅多模态 M2 配置：** 接收原始 RGB 的编程模型根据执行反馈修订机器人代码；CaP-Agent0 的文本 VDM 配置和文本编程模型 RL 不作为 VLM 主控的证据 | [GitHub](https://github.com/capgym/cap-x) · [项目](https://capgym.github.io/) |
| [**PhysMem: Scaling Test-Time Memory for Embodied Physical Reasoning**](https://arxiv.org/abs/2602.20323) | arXiv | 2026-02 | VLM 机器人规划器检索经验、假设和已验证的物理原理，通过针对性交互进行验证与应用；测试时更新记忆，而非模型权重 | [项目](https://phys-mem.github.io/) · [GitHub](https://github.com/haoyangli16/PhysMem) |
| [**MAESTRO: Orchestrating Robotics Modules with Coding Agents for Zero-Shot Generalist Robots**](https://arxiv.org/abs/2511.00917) | CoRL 2026 | 2025-11 | 视觉编程智能体依据视觉反馈编排感知、几何、规划与控制，并处理失败恢复；可选 VLA 作为可调用工具，代码与记忆改进不更新 VLM 参数 | [项目](https://maestro-robot.github.io/) · [GitHub](https://github.com/penn-pal-lab/maestro) |
| [**Reinforced Embodied Planning with Verifiable Reward for Real-World Robotic Manipulation (REVER / RoboFarseer)**](https://arxiv.org/abs/2509.25852) | arXiv | 2025-09 | VLM 生成子任务、检查完成情况、停止低层控制器或切换至下一子任务，并根据失败观测重新规划；控制器负责执行单个子任务 | [论文](https://arxiv.org/abs/2509.25852) |
| [**RoboDexVLM: Visual Language Model-Enabled Task Planning and Motion Control for Dexterous Robot Manipulation**](https://arxiv.org/abs/2503.01616) | arXiv | 2025-03 | VLM 利用技能库和记忆规划长时程灵巧操作并恢复失败；LangSAM 与 AnyGrasp 支持感知和抓取执行 | [GitHub](https://github.com/henryhcliu/robodex_vlm) · [项目](https://henryhcliu.github.io/robodexvlm/) |
| [**OmniManip: Towards General Robotic Manipulation via Object-Centric Interaction Primitives as Spatial Constraints**](https://arxiv.org/abs/2501.03841) | CVPR 2025 | 2025-01 | **计划／约束合成：** VLM 指定任务阶段和以物体为中心的交互约束，并通过重采样与渲染计划检查进行修订；数值优化和六维位姿跟踪执行选定计划；不据此声称 VLM 在执行期间持续重规划 | [项目](https://omnimanip.github.io/) |
| [**ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation**](https://arxiv.org/abs/2409.01652) | arXiv | 2024-09 | **计划／约束合成：** VLM 指定任务阶段与关系关键点约束程序；关键点跟踪和数值优化以闭环方式执行这些约束，无需学习得到的动作策略；不据此声称 VLM 在执行期间持续重规划 | [GitHub](https://github.com/huangwl18/ReKep) · [项目](https://rekep-robot.github.io/) |
| [**Wonderful Team: Zero-Shot Physical Task Planning with Visual LLMs**](https://arxiv.org/abs/2407.19094) | arXiv | 2024-07 | 视觉语言智能体根据场景图像共同规划、定位并验证机器人动作；利用反馈修订动作序列 | [GitHub](https://github.com/wonderful-team-robotics/wonderful_team_robotics) |
| [**ThinkGrasp: A Vision-Language System for Strategic Part Grasping in Clutter**](https://arxiv.org/abs/2407.11298) | CoRL 2024 | 2024-07 | GPT-4o 选择遮挡物移除顺序和目标部件，并在每次抓取后根据新图像修订决策；分割与抓取模型提供从属的感知和执行工具 | [项目](https://h-freax.github.io/thinkgrasp_page/) |
| [**Commonsense Reasoning for Legged Robot Adaptation with Vision-Language Models (VLM-PC)**](https://arxiv.org/abs/2407.02666) | ICRA 2025 | 2024-07 | VLM 根据观测和交互历史选择行走、攀爬与爬行技能，组合多技能计划并重新规划；学习得到的运动控制器执行其决策 | [GitHub](https://github.com/stanford-iris-lab/vlm-pc) |
| [**Manipulate-Anything: Automating Real-World Robots using Vision-Language Models**](https://arxiv.org/abs/2406.18915) | arXiv | 2024-06 | LLM 分解子任务，VLM 根据图像生成运动、选择抓取并验证结果，反馈触发重规划；下游行为克隆不构成对主控 VLM 的后训练 | [项目](https://robot-ma.github.io/) |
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
| [**FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning**](https://xiyuanyang45.github.io/FlashRobo/paper/FlashRobo.pdf) | 技术报告 | 2026-12 | 在 LIBERO 与 RoboDojo 上，对 PEAR 初始化的主控 VLM 进行**长度感知、成功率门控的 GRPO／LoRA**；组内成功率足够时，更短的成功 rollout 获得更高奖励。另行训练草稿模型以支持推测解码 | [GitHub](https://github.com/xiyuanyang45/FlashRobo) · [项目](https://xiyuanyang45.github.io/FlashRobo/) |
| [**Fast-RUA: Post-Training a Real-Time Robot-Use Agent**](https://arxiv.org/abs/2612.06021) | arXiv | 2026-12 | 对主控 VLM 进行**简洁专家轨迹 SFT → 在线 GRPO**；SFT 联合训练机器人使用轨迹与通用 VQA，随后在 LIBERO 中通过多轮交互与终局任务完成奖励进行强化学习 | [GitHub](https://github.com/roboterax/Fast-RUA) · [项目](https://roboterax.github.io/Fast-RUA/) |
| [**On-Policy Distillation for Compact VLM Planners in Physical Harnesses**](https://arxiv.org/abs/2612.03077) | arXiv | 2026-12 | 对 VLM 规划器进行 **SFT → OPD**；冻结教师在学生生成的交互历史上提供下一词元分布监督；感知、运动与 VLA 工具保持固定 | [论文](https://arxiv.org/abs/2612.03077) |
| [**InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning**](https://arxiv.org/abs/2612.04415) | arXiv | 2026-12 | 对高层 VLM 进行**轮次级 RL**；仅训练时使用的世界状态验证器，对固定符号技能、VLA 或 WAM 工具执行前后的规划提供奖励 | [项目](https://insync-robotics.github.io/) |
| [**Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning**](https://arxiv.org/abs/2612.02557) | arXiv | 2026-12 | 对依据图像和机器人状态生成末端指令的 VLM 进行**仿真 RL**，使用进度奖励、树结构课程和上下文退火；4B 版本利用 27B 模型进行**轨迹蒸馏 SFT → RL** | [论文](https://arxiv.org/abs/2612.02557) |
| [**RoMA: VLM as Universal Robot Policy via Environment Scaling**](https://arxiv.org/abs/2611.41797) | arXiv | 2026-11 | **SFT + RL**；合成可验证仿真环境；通过显式原语动作进行闭环推理 | [项目](https://vlm-as-policy.github.io/RoMA/) |
| [**RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation**](https://arxiv.org/abs/2611.32016) | arXiv | 2026-11 | **SFT → 多轮 GRPO**；先学习教师演示，再在 LiteHarness 中使用结果奖励进行交互学习 | [GitHub](https://github.com/aim-uofa/RoboHarness-RL) |
| [**Training Reasoning Models in Simulation to Natively Use Real Robots (PEAR)**](https://arxiv.org/abs/2611.18562) | arXiv | 2026-11 | **Robot-use RL**；此后训练阶段无需演示，推理模型生成末端执行器位姿 | [GitHub](https://github.com/mit-han-lab/pear) |
| [**SenseNova-RoboRSI**](https://huggingface.co/blog/sensenova/roborsi) | 作者报告 | 2026-11* | 利用交互监督与 VLA 演示进行**模型后训练／协同演化**；不能将 RSI 等同于 RL | [GitHub](https://github.com/OpenSenseNova/SenseNova-RoboRSI) · [报告](https://huggingface.co/blog/sensenova/roborsi) |
| [**ORA v0.1 + PEAR**](https://github.com/fast-rua/ORA#whats-new) | 项目报告 | 2026-11 | 在 ORA 上使用 PEAR 的**训练集成**；属于 ORA 的一种配置，并非独立论文或新的 RL 算法 | [GitHub](https://github.com/fast-rua/ORA) |
| [**HITCH: Teaching a Vision-Language Model to Operate a Humanoid through a Whole-Body Harness**](https://arxiv.org/abs/2611.08039) | arXiv | 2026-11 | 利用五项基础任务的教师轨迹，对控制 VLM 进行 **SFT／教师轨迹蒸馏**；学习得到的跟踪器执行其全身指令 | [项目](https://hitch.axell.top/) |
| [**RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling**](https://arxiv.org/abs/2611.40946) | arXiv | 2026-11 | 对本地 9B VLM 规划器进行 **SFT → 延迟对齐 DAgger → 成功轨迹微调**；在学生决策时刻暂停其交互历史并收集教师标签，视觉编码器保持冻结 | [论文](https://arxiv.org/abs/2611.40946) |
| [**EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL**](https://arxiv.org/abs/2611.26196) | arXiv | 2026-11 | 对 9B VLM 进行**黑盒教师轨迹蒸馏／SFT → 在线组相对 RL**，同时更新视觉和语言组件；成功奖励惩罚学生生成代码回合中的运行时错误 | [论文](https://arxiv.org/abs/2611.26196) |
| [**RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments**](https://arxiv.org/abs/2611.31002) | arXiv | 2026-11 | 使用约 1.7 万条教师多轮交互轨迹，对在仿真中观察并执行动作的编程智能体进行**全参数监督微调**。 | [GitHub](https://github.com/Einsia/RoboUniverse-10K) |
| [**CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic**](https://arxiv.org/abs/2610.40799) | arXiv | 2026-10 | **SFT → 多轮 RL**；仅在训练时使用的物理 critic 利用仿真器特权状态为每次请求分配信用 | [项目](https://waltstephen.github.io/captain/) |
| [**AgenticRoboRL: Bringing Coding-Agent Post-Training to Agentic Robotics**](https://arxiv.org/abs/2610.28589) | arXiv | 2026-10 | 跨 VLA 技能与代码生成 harness 对规划器进行 **SFT → 多轮 RL**；执行组件保持固定 | [GitHub](https://github.com/xinxinliu-ai/AgenticRoboRL) · [项目](https://xinxinliu-ai.github.io/AgenticRoboRL/) |
| [**PyRUA-Lean: Fewer Tokens, Better Action**](https://arxiv.org/abs/2610.01939) | arXiv | 2026-10 | 对 PyRUA-Lean Coder v0.1-4B 进行 **GRPO** 训练；已验证的训练配置包含原语和 VLA 工具，不能据此前沿模型的无 VLA 实验推断该小模型也具备无 VLA 能力 | [论文](https://arxiv.org/abs/2610.01939) |
| [**Replan for Error Recovery: Training Embodied VLMs through Verifiable Interaction with Action-Grouped Turn-GSPO**](https://arxiv.org/abs/2610.27003) | arXiv | 2026-10 | 对 ERR-VLM 进行 **SFT → 在线 RL（AGT-GSPO）**；VLM 选择有视觉定位的语义动作，并根据进度／错误反馈重规划，采用按动作分组的优势估计 | [论文](https://arxiv.org/abs/2610.27003) |
| [**Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics (ZAP)**](https://arxiv.org/abs/2610.35817) | arXiv | 2026-10 | 利用**自身生成的成功轨迹进行 SFT → 多轮 GRPO**；短程 GRPO 预热与前缀树搜索提供成功轨迹，随后使用稠密任务进度奖励进行仿真训练；无需前沿教师模型或真实机器人训练数据 | [论文](https://arxiv.org/abs/2610.35817) |
| [**World Action Agent: Harnessing VLMs for Robot Manipulation via World Action Rehearsal**](https://arxiv.org/abs/2609.29964) | arXiv | 2026-09 | 使用成功轨迹与经审核的恢复工具调用，对主控 VLM 进行 **SFT／轨迹蒸馏**；视觉工作空间与辅助智能体保持固定 | [论文](https://arxiv.org/abs/2609.29964) |
| [**RoboHarness: Minimal Coding Harness, General Robot Agents**](https://arxiv.org/abs/2610.14018) | arXiv | 2026-09 | 利用跨机器人形态／工具集的交互轨迹对 RoboCoder-27B 进行 **SFT**，并开展模型与 harness 迭代协同训练；训练实验见 v3 | [论文](https://arxiv.org/abs/2610.14018) |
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
| **RoboEscape** | 2026-12 | 从目标反向构造，组合可复用机制与依赖关系；通过符号搜索、容量检查、审查和 Isaac Sim 参考控制器执行筛选房间 | 生成包含隐藏线索、干扰项与不可逆动作的长程评测关卡；接纳关卡均有已物理执行的参考解 | [论文](https://arxiv.org/abs/2612.02012) · [GitHub](https://github.com/FudanCVL/roboescape) |
| **RoMA: VLM as Universal Robot Policy via Environment Scaling** | 2026-11 | 视觉编程智能体合成 5,000 个 SAPIEN 程序，包含初始场景、指令、目标状态、成功检查与近似失败反例；仿真测量与渲染反馈指导修订 | 直接使用合成环境对主控 VLM 进行 SFT 与 GRPO，研究环境规模与向未见仿真器、真实机器人的迁移 | [论文](https://arxiv.org/abs/2611.41797) · [项目](https://vlm-as-policy.github.io/RoMA/) |
| **RoboUniverse-10K** | 2026-11 | 从真实机器人视频构建 10,807 个 Isaac Sim 环境，包含场景、参考控制器和验证器；独立 QA 检查源视频一致性、重置／回放及误判成功／失败 | 兼容 Harbor 的隔离环境支持视觉编程智能体交互；已展示利用教师轨迹对主控模型进行 SFT。支持 RL 的基础设施不代表已报告 RL 训练 | [论文](https://arxiv.org/abs/2611.31002) · [GitHub](https://github.com/Einsia/RoboUniverse-10K) |
| **Gym-Anything for Robotics: Scaling Physical Simulations with Digital Agents** | 2026-10 | 编程智能体实现场景与任务相关物理过程；独立构建／审计循环检查物理证据、可解性、验证器、奖励及合法动作对仿真的利用漏洞 | 生成 RoboWorld，用于视觉编程智能体评测与上下文改进；代码策略生成的示范也用于训练下游 VLA，应与主控 VLM 后训练区分 | [论文](https://arxiv.org/abs/2610.40565) · [GitHub](https://github.com/gym-anything/robotics) |

**相关基础工作（范围更宽）：** [RoboGen](https://proceedings.mlr.press/v235/wang24cc.html)、[GenSim2](https://gensim2.github.io/) 与 [AnyTask](https://anytask.rai-inst.com/) 为下游策略学习生成机器人任务、场景、监督或示范，提供了可借鉴的合成方法，但不能仅据此认定其训练了作为机器人主要控制主体的 VLM。[RoboCodeVerse](https://arxiv.org/abs/2612.10470) 等仅生成资产的工作提供物体，而非完整的机器人使用任务。

---

## 📄 许可

原创整理文字与插图采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可，详见 [LICENSE](LICENSE)。此许可不适用于链接指向的第三方材料。
