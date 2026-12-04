<p align="center">
  <img src="assets/poinfra-logo.png" alt="POInfra" width="720">
</p>

<div align="center">
  <a href="https://poinfra-ai.github.io/"><img src="https://img.shields.io/badge/Homepage-poinfra--ai.github.io-245e91?logo=googlechrome&logoColor=white" alt="Homepage"></a>
  <a href="#projects"><img src="https://img.shields.io/badge/Papers-arXiv-B31B1B?logo=arxiv" alt="Papers"></a>
  <a href="#projects"><img src="https://img.shields.io/badge/Code-Project_Repositories-181717?logo=github" alt="Project repositories"></a>
  <a href="https://youtu.be/LGSe9EpH0lU"><img src="https://img.shields.io/badge/Video-Overview-FF0000?logo=youtube" alt="Video"></a>
</div>

<div align="center">

[![English](https://img.shields.io/badge/lang-English-blue.svg)](README.md)
[![简体中文](https://img.shields.io/badge/语言-简体中文-red.svg)](README.zh-CN.md)

</div>

<h1 align="center"><sub>POInfra: Policy Optimization for Generative Models</sub></h1>

<p align="center"><b>🌐 Homepage: <a href="https://poinfra-ai.github.io/">poinfra-ai.github.io</a></b> — research map, projects, results, videos and news</p>

**POInfra focuses on policy optimization for generative models.** We organize our work in three stages: **offline learning** of diffusion and flow policies from demonstrations and fixed datasets, **online RL policy optimization** that improves these policies through environment feedback, and **test-time planning** that spends extra computation at inference to make better decisions. The work spans single-agent robot control and multi-agent cooperation.

Our research began with **D2PPO**, which combines dispersive regularization for diffusion policy pretraining with PPO fine-tuning, and has grown along these three stages: DM1 and CoFlow for offline learning, D2PPO, OGPO, MA-FPPO and TeamFlowRL for online RL policy optimization, and G2MAF and MA-WAM for test-time planning.

**PO** stands for **Policy Optimization**, and **Infra** reflects our goal of building reusable infrastructure around this research. POInfra is the research hub that connects these projects: the [homepage](https://poinfra-ai.github.io/) gives the full overview, and this repository collects the papers, figures and links on GitHub. Each method runs from its own project repository.

## Research map

<div align="center">
  <a href="https://poinfra-ai.github.io/#research"><img src="https://raw.githubusercontent.com/POInfra-AI/poinfra-ai.github.io/main/assets/architecture_en.png" alt="POInfra research map: offline learning, online RL policy optimization and test-time planning, for single-agent and multi-agent settings" width="100%"></a>
</div>

## Video overview

A two-minute introduction to POInfra, with real robot demonstrations and multi-agent environments.

https://github.com/user-attachments/assets/c93f9101-ff76-4da4-84df-8372ea182742

## What's NEW!

- [2026/12] 🔥 The **POInfra homepage** is online: [poinfra-ai.github.io](https://poinfra-ai.github.io/).
- [2026/09] **POInfra** is launched. [Code](https://github.com/POInfra-AI/POInfra) · [Video](https://youtu.be/LGSe9EpH0lU)

**Online RL policy optimization**
- [2026/11] **TeamFlowRL** optimizes decentralized multi-agent flow policies online as a team. [Project](https://teamflowrl.github.io/) · [Paper](https://arxiv.org/abs/2611.32645) · [Code](https://github.com/teamflowrl/TeamFlowRL) · [Models](https://huggingface.co/teamflowrl/TeamFlowRL) · [Video](https://youtu.be/LGSe9EpH0lU)
- [2026/09] **MA-FPPO** fine-tunes flow-pretrained multi-agent policies online. [Project](https://ma-fppo.github.io/) · [Paper](https://arxiv.org/abs/2609.32594) · [Code](https://github.com/ma-fppo/MA-FPPO) · [Models](https://huggingface.co/ma-fppo/MA-FPPO)
- [2026/01] **OGPO** optimizes one-step generative policies online for real-time control; accepted at **ACM MM 2026**. [Project](https://ogpo-project.github.io/) · [Paper](https://arxiv.org/abs/2601.20701v2) · [Code](https://github.com/ogpo-project/OGPO)
- [2025/08] **D2PPO** pretrains a diffusion policy and fine-tunes it with PPO; accepted at **AAAI 2026**. [Project](https://guowei-zou.github.io/d2ppo/) · [Paper](https://arxiv.org/abs/2508.02644) · [Code](https://github.com/Guowei-Zou/d2ppo-release)

**Test-time planning**
- [2026/07] **G2MAF** guides multi-agent flow policies with Q-value gradients at test time. [Project](https://g2maf.github.io/) · [Paper](https://arxiv.org/abs/2609.31286) · [Code](https://github.com/g2maf/G2MAF)
- [2026/07] **MA-WAM** plans with multi-agent world-action models at test time. [Project](https://ma-wam.github.io/) · [Paper](https://arxiv.org/abs/2609.31281) · [Code](https://github.com/ma-wam/MA-WAM)

**Offline learning**
- [2026/05] **CoFlow** trains coordinated flow models on offline multi-agent data. [Project](https://guowei-zou.github.io/coflow/) · [Paper](https://arxiv.org/abs/2605.01457) · [Code](https://github.com/Guowei-Zou/coflow-release)
- [2025/10] **DM1** trains one-step MeanFlow policies for manipulation from demonstrations. [Project](https://guowei-zou.github.io/dm1/) · [Paper](https://arxiv.org/abs/2510.07865) · [Code](https://github.com/Guowei-Zou/dm1-release)

## Three stages, one question

POInfra aims to bring embodied intelligence into practical use, enabling robots to perform useful work in factories and homes and create tangible value. We focus on a central question: **How can generative models move from learning existing behavior to becoming decision-making policies that continually improve, adapt to new tasks, and act efficiently?** We answer it in three stages, each studied for both single-agent robot control and multi-agent cooperation.

### 1. Offline learning

Learn diffusion and flow policies from demonstrations and fixed datasets.

- **Single-agent:** **DM1** adds dispersive regularization to MeanFlow for one-step manipulation.
- **Multi-agent:** **CoFlow** learns coordinated few-step flow policies from offline multi-agent data.

### 2. Online RL policy optimization

Pretrain offline, then improve the policy through environment feedback.

- **Single-agent:** **D2PPO** fine-tunes dispersive diffusion policies with PPO; **OGPO** applies on-policy RL to one-step generative policies for real-time control.
- **Multi-agent:** **MA-FPPO** and **TeamFlowRL** fine-tune flow-pretrained multi-agent policies online.

### 3. Test-time planning

Guide or plan actions at inference time.

- **Multi-agent:** **G2MAF** steers multi-agent flow policies with Q-value gradients; **MA-WAM** plans with multi-agent world-action models.

All methods are evaluated on success rate, return or win rate, inference time and real-robot performance, together with the data, interaction and computation needed to reach them.

## Projects

| Stage | Setting | Method | Research focus | Paper | Project | Code | Models |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Offline learning | Single-agent | **DM1** | Dispersive MeanFlow for one-step manipulation | [arXiv](https://arxiv.org/abs/2510.07865) | [Website](https://guowei-zou.github.io/dm1/) | [DM1-release](https://github.com/Guowei-Zou/dm1-release) | [Google Drive](https://drive.google.com/drive/folders/1l5JZvx9OBXRW0A6Vy27aO967J85DaKh8?usp=sharing) |
| Offline learning | Multi-agent | **CoFlow** | Coordinated few-step flow for offline multi-agent decision-making | [arXiv](https://arxiv.org/abs/2605.01457) | [Website](https://guowei-zou.github.io/coflow/) | [CoFlow-release](https://github.com/Guowei-Zou/coflow-release) | [Hugging Face](https://huggingface.co/coflow-project/CoFlow-checkpoints) |
| Online RL | Single-agent | **D2PPO** | Diffusion policy pretraining with dispersive loss and PPO fine-tuning | [AAAI 2026 / arXiv](https://arxiv.org/abs/2508.02644) | [Website](https://guowei-zou.github.io/d2ppo/) | [D2PPO-release](https://github.com/Guowei-Zou/d2ppo-release) | [Google Drive](https://drive.google.com/drive/folders/1aNsu_TzotSxwpSWP5GmBYy8tVO8w2eDv?usp=drive_link) |
| Online RL | Single-agent | **OGPO** | One-step generative policy optimization for real-time robot control | [ACM MM 2026 / arXiv](https://arxiv.org/abs/2601.20701v2) | [Website](https://ogpo-project.github.io/) | [OGPO](https://github.com/ogpo-project/OGPO) | [Hugging Face](https://huggingface.co/ogpo-project/OGPO-checkpoints) |
| Online RL | Multi-agent | **MA-FPPO** | Multi-agent flow-pretrained policy optimization | [arXiv](https://arxiv.org/abs/2609.32594) | [Website](https://ma-fppo.github.io/) | [MA-FPPO-release](https://github.com/ma-fppo/MA-FPPO) | [Hugging Face](https://huggingface.co/ma-fppo/MA-FPPO) |
| Online RL | Multi-agent | **TeamFlowRL** | Online team policy optimization of decentralized multi-agent flow policies | [arXiv](https://arxiv.org/abs/2611.32645) | [Website](https://teamflowrl.github.io/) | [TeamFlowRL](https://github.com/teamflowrl/TeamFlowRL) | [Hugging Face](https://huggingface.co/teamflowrl/TeamFlowRL) |
| Test-time planning | Multi-agent | **G2MAF** | Test-time gradient guidance for multi-agent flow policies | [arXiv](https://arxiv.org/abs/2609.31286) | [Website](https://g2maf.github.io/) | [G2MAF-release](https://github.com/g2maf/G2MAF) | [Hugging Face](https://huggingface.co/g2maf/G2MAF) |
| Test-time planning | Multi-agent | **MA-WAM** | Multi-agent world-action modeling for test-time planning | [arXiv](https://arxiv.org/abs/2609.31281) | [Website](https://ma-wam.github.io/) | [MA-WAM-release](https://github.com/ma-wam/MA-WAM) | [Hugging Face](https://huggingface.co/ma-wam/MA-WAM) |

All linked repositories are public. Each method is released in its own repository rather than as a module of a single package; see each repository for setup, data, checkpoints and evaluation.

## Research motivations

### D2PPO — Framework

<p align="center">
  <a href="https://guowei-zou.github.io/d2ppo/"><img src="assets/framework/d2ppo.png" alt="D2PPO framework" width="900"></a>
</p>

[Project](https://guowei-zou.github.io/d2ppo/)

### OGPO

<p align="center">
  <a href="https://ogpo-project.github.io/"><img src="assets/motivation/ogpo.png" alt="OGPO research motivation" width="900"></a>
</p>

[Project](https://ogpo-project.github.io/)

### CoFlow

<p align="center">
  <a href="https://guowei-zou.github.io/coflow/"><img src="assets/motivation/coflow.png" alt="CoFlow research motivation" width="900"></a>
</p>

[Project](https://guowei-zou.github.io/coflow/)

### MA-FPPO

<p align="center">
  <a href="https://ma-fppo.github.io/"><img src="assets/motivation/ma-fppo.webp" alt="MA-FPPO research motivation" width="900"></a>
</p>

[Project](https://ma-fppo.github.io/)

### TeamFlowRL

<p align="center">
  <a href="https://teamflowrl.github.io/"><img src="assets/motivation/teamflowrl.png" alt="TeamFlowRL research motivation" width="900"></a>
</p>

[Project](https://teamflowrl.github.io/)

### G2MAF

<p align="center">
  <a href="https://g2maf.github.io/"><img src="assets/motivation/g2maf.webp" alt="G2MAF research motivation" width="900"></a>
</p>

[Project](https://g2maf.github.io/)

### MA-WAM

<p align="center">
  <a href="https://ma-wam.github.io/"><img src="assets/motivation/ma-wam.webp" alt="MA-WAM research motivation" width="900"></a>
</p>

[Project](https://ma-wam.github.io/)

## Contributing

We welcome discussions about generative policy optimization, reproducibility, and components that could be shared across projects. Open an [issue](https://github.com/POInfra-AI/POInfra/issues) for cross-project ideas. For a method-specific question or bug, use the corresponding implementation repository.

## Citation

If POInfra helps your research, please cite it as follows. Please also cite the papers corresponding to the methods you use; BibTeX entries are available on each project's website.

```bibtex
@misc{zou2026poinfra,
  title        = {{POInfra}: Policy Optimization for Generative Models},
  author       = {Zou, Guowei and Wu, Hejun},
  year         = {2026},
  howpublished = {\url{https://github.com/POInfra-AI/POInfra}},
  note         = {Project page: \url{https://poinfra-ai.github.io/}}
}
```

## Maintainer

[Guowei Zou](https://guowei-zou.github.io/Guowei-Zou/) · Sun Yat-sen University · Website: [poinfra-ai.github.io](https://poinfra-ai.github.io/)

## Further Directions for Real-World Deployment

Following the path from learning to deployment, we are extending this research in eight directions:

1. **Expand training data.** Explore world models as a source of generated data to address data scarcity in embodied intelligence and provide richer scenarios and behavioral experience for policy learning.
2. **Build training environments closer to reality.** Learn world models from real interactions and use them as simulation environments for reinforcement learning, exploring ways to reduce the gap between simulation and reality.
3. **Improve performance beyond dataset coverage.** Optimize pretrained policies through online reinforcement learning so robots can adjust their behavior using environment feedback and explore effective solutions beyond existing data.
4. **Reduce the cost of adapting to new tasks.** Study in-context learning so robots can use task examples and interaction experience to adapt, reducing the need for parameter fine-tuning during deployment.
5. **Meet real-time control requirements.** Study one-step generative models and their policy optimization to reduce action generation latency while improving task performance.
6. **Enable decisions that anticipate future outcomes.** Study latent world models and world-model-based test-time planning to improve current decisions by predicting future states and action outcomes.
7. **Support failure recovery and long-horizon tasks.** Explore Agent RL so robots can identify failures from execution feedback, revise plans, attempt recovery, and coordinate multiple steps to complete tasks.
8. **Advance cooperation among embodied robots.** Develop large-scale datasets and simulation environments for multi-agent embodied intelligence, and study policy optimization for physical interaction and cooperation so multiple robots can work together in industrial and everyday settings.
