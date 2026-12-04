<p align="center">
  <img src="assets/poinfra-logo.png" alt="POInfra" width="720">
</p>

<div align="center">
  <a href="https://poinfra-ai.github.io/"><img src="https://img.shields.io/badge/Homepage-poinfra--ai.github.io-245e91?logo=googlechrome&logoColor=white" alt="Homepage"></a>
  <a href="#项目"><img src="https://img.shields.io/badge/Papers-arXiv-B31B1B?logo=arxiv" alt="Papers"></a>
  <a href="#项目"><img src="https://img.shields.io/badge/Code-Project_Repositories-181717?logo=github" alt="Project repositories"></a>
  <a href="https://youtu.be/LGSe9EpH0lU"><img src="https://img.shields.io/badge/Video-Overview-FF0000?logo=youtube" alt="Video"></a>
</div>

<div align="center">

[![English](https://img.shields.io/badge/lang-English-blue.svg)](README.md)
[![简体中文](https://img.shields.io/badge/语言-简体中文-red.svg)](README.zh-CN.md)

</div>

<h1 align="center"><sub>POInfra：生成模型的策略优化</sub></h1>

<p align="center"><b>🌐 主页：<a href="https://poinfra-ai.github.io/">poinfra-ai.github.io</a></b> —— 研究版图、项目、结果、视频与最新动态</p>

**POInfra 聚焦生成模型的策略优化。** 我们的工作分为三个阶段：**离线学习**，从演示和固定数据集中学习扩散与流策略；**在线强化学习策略优化**，通过环境反馈改进这些策略；**测试时规划**，在推理时投入额外计算做出更好的决策。研究对象覆盖单智能体机器人控制和多智能体协作。

我们的研究始于 **D2PPO**，将扩散策略预训练中的分散正则化与 PPO 微调相结合，随后沿三个阶段展开：离线学习有 DM1 和 CoFlow，在线强化学习策略优化有 D2PPO、OGPO、MA-FPPO 和 TeamFlowRL，测试时规划有 G2MAF 和 MA-WAM。

**PO** 代表 **Policy Optimization（策略优化）**，**Infra** 体现了围绕这一方向构建可复用基础设施的目标。POInfra 是连接这些项目的研究入口：[主页](https://poinfra-ai.github.io/)提供完整介绍，本仓库在 GitHub 上汇集论文、图示和链接，各方法的实现分别在各自的项目仓库中运行。

## 研究版图

<div align="center">
  <a href="https://poinfra-ai.github.io/#research"><img src="https://raw.githubusercontent.com/POInfra-AI/poinfra-ai.github.io/main/assets/architecture_zh.png" alt="POInfra 研究版图：离线学习、在线强化学习策略优化与测试时规划，覆盖单智能体与多智能体" width="100%"></a>
</div>

## 视频介绍

两分钟了解 POInfra 的整体思路，包含真实机械臂与多智能体环境演示。

https://github.com/user-attachments/assets/c93f9101-ff76-4da4-84df-8372ea182742

## 最新动态

- [2026/12] 🔥 **POInfra 主页**上线：[poinfra-ai.github.io](https://poinfra-ai.github.io/)。
- [2026/09] **POInfra** 正式上线。 [Code](https://github.com/POInfra-AI/POInfra) · [Video](https://youtu.be/LGSe9EpH0lU)

**在线强化学习策略优化**
- [2026/11] **TeamFlowRL** 对去中心化多智能体流策略做在线团队策略优化。 [Project](https://teamflowrl.github.io/) · [Paper](https://arxiv.org/abs/2611.32645) · [Code](https://github.com/teamflowrl/TeamFlowRL) · [Models](https://huggingface.co/teamflowrl/TeamFlowRL) · [Video](https://youtu.be/LGSe9EpH0lU)
- [2026/09] **MA-FPPO** 在线微调经流模型预训练的多智能体策略。 [Project](https://ma-fppo.github.io/) · [Paper](https://arxiv.org/abs/2609.32594) · [Code](https://github.com/ma-fppo/MA-FPPO) · [Models](https://huggingface.co/ma-fppo/MA-FPPO)
- [2026/01] **OGPO** 在线优化一步生成策略，用于实时控制；已录用至 **ACM MM 2026**。 [Project](https://ogpo-project.github.io/) · [Paper](https://arxiv.org/abs/2601.20701v2) · [Code](https://github.com/ogpo-project/OGPO)
- [2025/08] **D2PPO** 预训练扩散策略并用 PPO 微调；已录用至 **AAAI 2026**。 [Project](https://guowei-zou.github.io/d2ppo/) · [Paper](https://arxiv.org/abs/2508.02644) · [Code](https://github.com/Guowei-Zou/d2ppo-release)

**测试时规划**
- [2026/07] **G2MAF** 测试时用 Q 值梯度引导多智能体流策略。 [Project](https://g2maf.github.io/) · [Paper](https://arxiv.org/abs/2609.31286) · [Code](https://github.com/g2maf/G2MAF)
- [2026/07] **MA-WAM** 测试时用多智能体世界动作模型做规划。 [Project](https://ma-wam.github.io/) · [Paper](https://arxiv.org/abs/2609.31281) · [Code](https://github.com/ma-wam/MA-WAM)

**离线学习**
- [2026/05] **CoFlow** 在离线多智能体数据上训练协同流模型。 [Project](https://guowei-zou.github.io/coflow/) · [Paper](https://arxiv.org/abs/2605.01457) · [Code](https://github.com/Guowei-Zou/coflow-release)
- [2025/10] **DM1** 从演示中训练机器人操作的一步 MeanFlow 策略。 [Project](https://guowei-zou.github.io/dm1/) · [Paper](https://arxiv.org/abs/2510.07865) · [Code](https://github.com/Guowei-Zou/dm1-release)

## 三个阶段，一个核心问题

POInfra 的核心目标是推动具身智能落地，让机器人走进工厂和千家万户，在真实环境中完成有用的工作，创造生产力和实际价值。围绕这一目标，我们关注一个核心问题：**如何让生成模型从学习已有行为，走向能够持续改进、适应新任务并高效执行的决策策略？** 我们分三个阶段回答这个问题，每个阶段都同时研究单智能体机器人控制和多智能体协作。

### 1. 离线学习

从演示和固定数据集中学习扩散与流策略。

- **单智能体：** **DM1** 给 MeanFlow 加入分散正则化，实现一步机器人操作。
- **多智能体：** **CoFlow** 从离线多智能体数据中学习协同的少步流策略。

### 2. 在线强化学习策略优化

先离线预训练，再通过环境反馈改进策略。

- **单智能体：** **D2PPO** 用 PPO 微调带分散损失的扩散策略；**OGPO** 对一步生成策略做在线强化学习，面向实时控制。
- **多智能体：** **MA-FPPO** 与 **TeamFlowRL** 在线微调经流模型预训练的多智能体策略。

### 3. 测试时规划

推理时引导或规划动作。

- **多智能体：** **G2MAF** 用 Q 值梯度引导多智能体流策略；**MA-WAM** 用多智能体世界动作模型做规划。

所有方法都用成功率、回报或胜率、推理时间和真机表现来检验，同时关注达到这些表现所需的数据、交互与计算成本。

## 项目

| 阶段 | 场景 | 方法 | 研究内容 | 论文 | 项目页 | 代码 | 模型 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 离线学习 | 单智能体 | **DM1** | 带分散正则化的一步 MeanFlow 操作策略 | [arXiv](https://arxiv.org/abs/2510.07865) | [项目页](https://guowei-zou.github.io/dm1/) | [DM1-release](https://github.com/Guowei-Zou/dm1-release) | [Google Drive](https://drive.google.com/drive/folders/1l5JZvx9OBXRW0A6Vy27aO967J85DaKh8?usp=sharing) |
| 离线学习 | 多智能体 | **CoFlow** | 面向离线多智能体决策的协同少步流生成 | [arXiv](https://arxiv.org/abs/2605.01457) | [项目页](https://guowei-zou.github.io/coflow/) | [CoFlow-release](https://github.com/Guowei-Zou/coflow-release) | [Hugging Face](https://huggingface.co/coflow-project/CoFlow-checkpoints) |
| 在线强化学习 | 单智能体 | **D2PPO** | 分散损失下的扩散策略预训练与 PPO 微调 | [AAAI 2026 / arXiv](https://arxiv.org/abs/2508.02644) | [项目页](https://guowei-zou.github.io/d2ppo/) | [D2PPO-release](https://github.com/Guowei-Zou/d2ppo-release) | [Google Drive](https://drive.google.com/drive/folders/1aNsu_TzotSxwpSWP5GmBYy8tVO8w2eDv?usp=drive_link) |
| 在线强化学习 | 单智能体 | **OGPO** | 面向实时机器人控制的一步生成式策略优化 | [ACM MM 2026 / arXiv](https://arxiv.org/abs/2601.20701v2) | [项目页](https://ogpo-project.github.io/) | [OGPO](https://github.com/ogpo-project/OGPO) | [Hugging Face](https://huggingface.co/ogpo-project/OGPO-checkpoints) |
| 在线强化学习 | 多智能体 | **MA-FPPO** | 多智能体流预训练策略优化 | [arXiv](https://arxiv.org/abs/2609.32594) | [项目页](https://ma-fppo.github.io/) | [MA-FPPO-release](https://github.com/ma-fppo/MA-FPPO) | [Hugging Face](https://huggingface.co/ma-fppo/MA-FPPO) |
| 在线强化学习 | 多智能体 | **TeamFlowRL** | 多智能体流策略的在线团队策略优化 | [arXiv](https://arxiv.org/abs/2611.32645) | [项目页](https://teamflowrl.github.io/) | [TeamFlowRL](https://github.com/teamflowrl/TeamFlowRL) | [Hugging Face](https://huggingface.co/teamflowrl/TeamFlowRL) |
| 测试时规划 | 多智能体 | **G2MAF** | 多智能体流策略的测试时梯度引导 | [arXiv](https://arxiv.org/abs/2609.31286) | [项目页](https://g2maf.github.io/) | [G2MAF-release](https://github.com/g2maf/G2MAF) | [Hugging Face](https://huggingface.co/g2maf/G2MAF) |
| 测试时规划 | 多智能体 | **MA-WAM** | 用于测试时规划的多智能体世界动作建模 | [arXiv](https://arxiv.org/abs/2609.31281) | [项目页](https://ma-wam.github.io/) | [MA-WAM-release](https://github.com/ma-wam/MA-WAM) | [Hugging Face](https://huggingface.co/ma-wam/MA-WAM) |

所有链接的仓库均已公开。各方法分别在独立仓库中发布，尚未整合为统一软件包；安装、数据、检查点和评估流程见各仓库说明。

## 研究动机

### D2PPO：方法框架

<p align="center">
  <a href="https://guowei-zou.github.io/d2ppo/"><img src="assets/framework/d2ppo.png" alt="D2PPO 方法框架" width="900"></a>
</p>

[项目页](https://guowei-zou.github.io/d2ppo/)

### OGPO

<p align="center">
  <a href="https://ogpo-project.github.io/"><img src="assets/motivation/ogpo.png" alt="OGPO 研究动机" width="900"></a>
</p>

[项目页](https://ogpo-project.github.io/)

### CoFlow

<p align="center">
  <a href="https://guowei-zou.github.io/coflow/"><img src="assets/motivation/coflow.png" alt="CoFlow 研究动机" width="900"></a>
</p>

[项目页](https://guowei-zou.github.io/coflow/)

### MA-FPPO

<p align="center">
  <a href="https://ma-fppo.github.io/"><img src="assets/motivation/ma-fppo.webp" alt="MA-FPPO 研究动机" width="900"></a>
</p>

[项目页](https://ma-fppo.github.io/)

### TeamFlowRL

<p align="center">
  <a href="https://teamflowrl.github.io/"><img src="assets/motivation/teamflowrl.png" alt="TeamFlowRL 研究动机" width="900"></a>
</p>

[项目页](https://teamflowrl.github.io/)

### G2MAF

<p align="center">
  <a href="https://g2maf.github.io/"><img src="assets/motivation/g2maf.webp" alt="G2MAF 研究动机" width="900"></a>
</p>

[项目页](https://g2maf.github.io/)

### MA-WAM

<p align="center">
  <a href="https://ma-wam.github.io/"><img src="assets/motivation/ma-wam.webp" alt="MA-WAM 研究动机" width="900"></a>
</p>

[项目页](https://ma-wam.github.io/)

## 参与贡献

欢迎围绕生成式策略优化、结果复现和跨项目公共组件开展讨论。跨项目的建议可以提交到本仓库的 [Issues](https://github.com/POInfra-AI/POInfra/issues)，具体方法的问题或缺陷请提交到对应的实现仓库。

## 引用

如果 POInfra 对你的研究有帮助，请按以下格式引用；使用具体方法时，也请引用对应论文，BibTeX 见各项目网站。

```bibtex
@misc{zou2026poinfra,
  title        = {{POInfra}: Policy Optimization for Generative Models},
  author       = {Zou, Guowei and Wu, Hejun},
  year         = {2026},
  howpublished = {\url{https://github.com/POInfra-AI/POInfra}},
  note         = {Project page: \url{https://poinfra-ai.github.io/}}
}
```

## 维护者

[Guowei Zou](https://guowei-zou.github.io/Guowei-Zou/) · 中山大学 · 网站：[poinfra-ai.github.io](https://poinfra-ai.github.io/)

## 面向实际部署的进一步探索

沿着从学习到部署的过程，POInfra 将研究拓展到以下八个方向：

1. **拓展训练数据。** 利用世界模型生成数据，缓解具身智能数据不足的问题，为策略学习提供更丰富的场景和行为经验。
2. **构建更贴近现实的训练环境。** 从真实交互数据中学习世界模型，将其作为强化学习的仿真环境，探索缩小仿真与现实差距的方法。
3. **改善数据覆盖之外的表现。** 通过在线强化学习优化预训练策略，让机器人根据环境反馈调整行为，探索已有数据之外的有效解决方案。
4. **降低新任务适配成本。** 研究上下文学习，让机器人利用任务示例与交互经验适应新任务，减少部署时进行参数微调的需求。
5. **满足实时控制需求。** 研究一步生成模型及其策略优化方法，减少动作生成延迟，在提高响应速度的同时改进任务表现。
6. **增强前瞻决策能力。** 研究隐空间世界模型与基于世界模型的测试时规划，通过预测未来状态和行动后果优化当前决策。
7. **支持失败恢复与长程任务。** 探索 Agent RL，让机器人根据执行反馈识别失败、调整计划并尝试恢复，协调多个步骤完成任务。
8. **推动多机器人具身协作。** 构建大规模多智能体具身数据集与仿真环境，研究面向物理交互和真实协作需求的策略优化算法，让多个机器人能够共同完成生产与生活中的任务。
