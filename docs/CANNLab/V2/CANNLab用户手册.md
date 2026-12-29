# CANNLab 用户手册

## 文档版本记录

| 版本 | 日期 | 作者 | 说明 |
|:---|:---|:---|:---|
| V1.0 | 2026-05-28 | maoyuanxing | 初始版本 |
| V2.0 | 2026-07-03 | miaoxuedan | 修订版本 |
| V3.0 | 2026-08-17 | liudi5525 | 章节重构与优化 |
| V4.0 | 2026-12-15 | weekndyyy | 新增第 4 章 AI 工作台，调整章节顺序 |

---

## 目录

- [CANNLab 用户手册](#cannlab-用户手册)
  - [文档版本记录](#文档版本记录)
  - [目录](#目录)
  - [1. 产品简介](#1-产品简介)
    - [1.1 概述](#11-概述)
    - [1.2 产品特点](#12-产品特点)
    - [1.3 应用场景](#13-应用场景)
    - [1.4 基本概念](#14-基本概念)
  - [2. 快速入门](#2-快速入门)
    - [2.1 前提条件](#21-前提条件)
    - [2.2 操作步骤](#22-操作步骤)
      - [2.2.1 创建环境](#221-创建环境)
      - [2.2.2 使用环境](#222-使用环境)
        - [2.2.2.1 WebIDE 连接](#2221-webide-连接)
        - [2.2.2.2 本地 VS Code 连接](#2222-本地-vs-code-连接)
    - [2.3 验证结果](#23-验证结果)
  - [3. 用户指南](#3-用户指南)
    - [3.1 环境申请](#31-环境申请)
      - [3.1.1 环境提供的算力规格](#311-环境提供的算力规格)
      - [3.1.2 使用规则](#312-使用规则)
      - [3.1.3 环境申请限制](#313-环境申请限制)
      - [3.1.4 闲时环境自动关机](#314-闲时环境自动关机)
    - [3.2 环境管理](#32-环境管理)
    - [3.3 环境数据](#33-环境数据)
      - [3.3.1 数据持久化存储](#331-数据持久化存储)
      - [3.3.2 文件上传与下载](#332-文件上传与下载)
    - [3.4 代码工程管理](#34-代码工程管理)
      - [3.4.1 代码自动拉取](#341-代码自动拉取)
      - [3.4.2 Git 免密操作](#342-git-免密操作)
      - [3.4.3 切换工程目录](#343-切换工程目录)
      - [3.4.4 分支管理](#344-分支管理)
    - [3.5 镜像管理](#35-镜像管理)
      - [3.5.1 查看当前镜像版本](#351-查看当前镜像版本)
      - [3.5.2 镜像版本更新](#352-镜像版本更新)
      - [3.5.3 内置CANN软件包查看与升级](#353-内置cann软件包查看与升级)
        - [3.5.3.1 查询 CANN 版本](#3531-查询-cann-版本)
        - [3.5.3.2 升级 CANN 版本](#3532-升级-cann-版本)
      - [3.5.4 内置开发工具](#354-内置开发工具)
        - [3.5.4.1 Ascend C Toolkit（算子开发插件）](#3541-ascend-c-toolkit算子开发插件)
        - [3.5.4.2 PyPTO Toolkit](#3542-pypto-toolkit)
        - [3.5.4.3 CANNBot 智能编程助手](#3543-cannbot-智能编程助手)
    - [3.6 环境驱动版本查看与升级](#36-环境驱动版本查看与升级)
      - [3.6.1 查询驱动版本](#361-查询驱动版本)
      - [3.6.2 驱动版本升级](#362-驱动版本升级)
    - [3.7 VS Code 连接基本使用](#37-vs-code-连接基本使用)
      - [3.7.1 登录 AtomGit 账号](#371-登录-atomgit-账号)
      - [3.7.2 连接算力环境](#372-连接算力环境)
      - [3.7.3 主动断开SSH连接](#373-主动断开ssh连接)
      - [3.7.4 退出 AtomGit 账号登录](#374-退出-atomgit-账号登录)
      - [3.7.5 重置云环境的SSH凭据](#375-重置云环境的ssh凭据)
  - [4. AI 工作台](#4-ai-工作台)
    - [4.1 概述与定位](#41-概述与定位)
    - [4.2 前提条件与开通](#42-前提条件与开通)
    - [4.3 快速入门](#43-快速入门)
    - [4.4 与 Agent 对话](#44-与-agent-对话)
    - [4.5 使用技能与工作流](#45-使用技能与工作流)
    - [4.6 查看文件与变更](#46-查看文件与变更)
    - [4.7 约束与限制](#47-约束与限制)
  - [5. 常见问题](#5-常见问题)
    - [5.1 创建环境类问题](#51-创建环境类问题)
      - [Q1：创建环境时提示资源不足](#q1创建环境时提示资源不足)
    - [5.2 WebIDE 连接类问题](#52-webide-连接类问题)
      - [Q1：WebIDE 间歇性提示“网络不稳定，webide恢复中，请稍后（28秒）”](#q1webide-间歇性提示网络不稳定webide恢复中请稍后28秒)
      - [Q2：使用过程中，页面突然提示："WebIDE环境准备中，大约需要1-2分钟，请您耐心等待"](#q2使用过程中页面突然提示webide环境准备中大约需要1-2分钟请您耐心等待)
      - [Q3：WebIDE 提示网络连接不稳定或连接被抢占](#q3webide-提示网络连接不稳定或连接被抢占)
    - [5.3 VS Code 连接类问题](#53-vs-code-连接类问题)
      - [Q1：VS Code 断连后如何重连？何时需要通过 AtomGit 重新授权？](#q1vs-code-断连后如何重连何时需要通过-atomgit-重新授权)
      - [Q2: VS Code 无法连接排查思路](#q2-vs-code-无法连接排查思路)
      - [Q3: Could not establish connection（多台电脑同时连接）](#q3-could-not-establish-connection多台电脑同时连接)
      - [Q4: Could not establish connection（Bad permissions）](#q4-could-not-establish-connectionbad-permissions)
    - [5.4 其它问题](#54-其它问题)
      - [Q1：编译算子时提示找不到头文件](#q1编译算子时提示找不到头文件)
      - [Q2：找不到代码工程目录](#q2找不到代码工程目录)
  - [6. 问题反馈](#6-问题反馈)
    - [6.1 问题反馈](#61-问题反馈)
  - [7. 约束与限制](#7-约束与限制)
    - [7.1 约束与限制](#71-约束与限制)
  - [8. 附录](#8-附录)
    - [8.1 附录](#81-附录)
  - [9. 版本历程](#9-版本历程)
    - [9.1 版本历程](#91-版本历程)
      - [2026年11月](#2026年11月)
      - [2026年10月](#2026年10月)
      - [2026年9月](#2026年9月)
      - [2026年8月](#2026年8月)
      - [2026年7月](#2026年7月)
      - [2026年6月](#2026年6月)
      - [2026年5月](#2026年5月)
      - [2026年4月](#2026年4月)
      - [2026年3月](#2026年3月)
      - [2026年2月](#2026年2月)
      - [2026年1月](#2026年1月)
      - [2025年12月](#2025年12月)

---

## 1. 产品简介

### 1.1 概述

CANNLab 是 CANN 社区推出的提供 NPU 算力资源的一站式云开发平台。平台面向 CANN 生态的算子开发、模型训练与推理、AI 应用开发等场景，为开发者提供**开箱即用**的云端开发环境。

开发者无需在本地安装 CANN 工具链，通过 [AtomGit](https://gitcode.com/cann) 上的 CANN 开源仓库入口即可进入平台，按需申请算力。您可以使用 WebIDE，或通过本地 Visual Studio Code（VS Code）远程连接进行开发。

### 1.2 产品特点

| 特点 | 说明 |
|:---|:---|
| **零配置开发环境** | 预装 WebIDE、Git、CANN 基础包（当前为 9.0.0 正式版本）及算子开发插件，开箱即用 |
| **多种算力规格** | 支持 A2、A3 昇腾算力环境以及 950 仿真(CPU) 环境 |
| **双端连接** | 支持 WebIDE（浏览器直接使用）与本地 VS Code Remote-SSH 远程连接 |
| **数据持久化** | 持久化目录 `/mnt/workspace` 和 `/home` 在环境关机后数据保留，保障代码安全 |
| **免费算力** | 开发者可获得 100 卡时的初始免费额度，之后可用积分兑换更多卡时。 |
| **工具链集成** | 内置 Ascend C Toolkit 算子开发插件、PyPTO Toolkit、CANNBot 智能编程助手等开发工具 |

### 1.3 应用场景

**场景一：昇腾算子开发**

在创建 NPU 实例时，通过选择 `cann_9.0.0_py3.11_(A2/A3)_${version}` 和 `cann_9.1.0_py3.11_(A2/A3)_${version}` 系列模板，基于预置的 CANN 环境和 Ascend C Toolkit 插件，在云端完成 Ascend C 自定义算子的开发、编译、调试与性能调优。支持标准自定义算子和 pyasc 算子的新建、编译、异常检测与性能分析。

**场景二：模型训练与推理**

在创建 NPU 实例时，通过选择 `cann_9.0.0_py3.11_(A2/A3)_${version}` 和 `cann_9.1.0_py3.11_(A2/A3)_${version}` 系列模板或`cann_9.1.0_py3.12_A3_for_ai_open_${version}`模板，利用 A2/A3 NPU 算力，进行轻量级大模型的 SFT 微调、推理部署及模型评估。

| 训练与推理方向 | 典型实践 | 参考课程与案例 |
|:---|:---|:---|
| **基础模型训练** | 以 MNIST 手写数字识别为例，完成数据加载、模型构建、训练与评估，并通过 SwanLab 查看训练曲线 | [MNIST 模型训练入门](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/mnist) |
| **大模型监督微调（SFT）** | 以 Qwen3-1.7B 的 Wordle 任务为例，学习 SFT 原理、TorchTitan/FSDP 框架、数据与训练配置，完成基线训练及微调前后的推理评测 | [Wordle SFT 监督微调](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/sft_training_pipeline) |
| **领域模型微调** | 面向医学问答、数学解题等任务，实践全参数微调与 LoRA 参数高效微调，完成训练监控、模型保存与推理验证 | [Qwen3 医学场景微调](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/qwen3_medical_sft)、[Qwen2.5 数学解题 LoRA 微调](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/math_solver_qwen2.5_lora) |
| **强化学习训练（RL）** | 基于 verl、vLLM-Ascend 与 GRPO 算法，开展 Wordle 多轮强化学习训练，实践奖励设计、训练指标监控、超参数调优与稳定性分析 | [Wordle 强化学习实战](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/rl_training_pipeline) |
| **训练性能优化** | 学习融合算子接入、Attention 与变长注意力优化、Sequence Packing，以及 FSDP、张量并行和上下文并行的通信分析，对比训练吞吐量与显存占用 | [SFT 中阶训练优化](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/sft_training_pipeline)、[RL 中阶训练后端实践](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/rl_training_pipeline) |
| **大模型推理与优化** | 跑通 Qwen3-1.7B、Qwen3-8B 推理，开展 Profiling 分析、RMSNorm 融合与模型量化；在 Qwen3-8B 实践中进一步对比图执行模式和权重预取效果 | [Qwen3 大模型推理系列](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/llm_inference) |
| **模型转换与离线推理** | 以 YOLOv13 为例，完成 ONNX 导出、ATC 编译 OM 模型、ACL C++ 推理、后处理与可视化，并开展多流性能调优 | [YOLOv13 离线推理实践](https://gitcode.com/cann/cann-learning-hub/tree/master/reference_practice/yolov13_offline_inference) |
| **多模态与生成模型推理** | 体验 LongCat-Next 的文本生成、图像理解、语音及图像生成任务；以 Sana-Video 为例，完成基线运行、Profiling 与融合优化验证 | [LongCat-Next 单卡推理](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/llm_inference/longcat_next)、[Sana-Video 推理优化](https://gitcode.com/cann/cann-learning-hub/tree/master/reference_practice/model_inference_optimization/sana_video) |

**场景三：AI 应用开发**

在创建 NPU 实例时，通过选择 `cann_9.1.0_py3.12_A3_for_ai_open_${version}`模板，基于 CANNLab 云端环境，进行 RAG 检索增强生成、语音与多模态交互、具身智能与机器人应用等 AI 应用场景。

| 应用方向 | 典型实践 | 参考课程与案例 |
|:---|:---|:---|
| **RAG 知识库问答** | 将 Markdown、TXT 文档切分并向量化，构建向量索引，调用本地大模型生成带来源引用的答案，验证回答与拒答效果 | [本地 RAG 知识库实践](https://gitcode.com/cann/cann-learning-hub/blob/master/reference_practice/ai_application_development/rag_knowledge_base.ipynb) |
| **智能视觉应用** | 开展图像分类、YOLO 目标检测与多目标跟踪，实践模型转换、推理调用、结果可视化及性能调优 | [YOLOv13 离线推理](https://gitcode.com/cann/cann-learning-hub/tree/master/reference_practice/yolov13_offline_inference)、[智能视觉系统开发](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ai_computing_embedded_system/06_vision_dev) |
| **语音与多模态交互** | 结合语音识别、语音合成、声音复刻、OCR 与大模型，构建语音和视觉交互应用；体验图像理解与图像生成 | [端云协同与多模态实验](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ascend_multimodal_practice)、[LongCat-Next 多模态推理](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/llm_inference/longcat_next) |
| **智能体交互实践** | 以 Wordle 游戏智能体为例，实践多轮交互、环境反馈、奖励函数设计与强化学习训练，验证智能体完成任务的效果 | [Wordle 强化学习实战](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/rl_training_pipeline) |
| **推荐与检索应用** | 实践点击率预测、用户兴趣建模、双塔召回与向量检索，完成推荐模型训练、导出与推理验证 | [Torch-RecHub 推荐系统实战](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/torch-rechub) |
| **垂直领域应用定制** | 基于领域数据进行模型微调，面向医学问答、数学解题等任务，完成数据准备、模型训练、推理与效果评估 | [Qwen3 医学模型微调](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/qwen3_medical_sft)、[数学解题模型微调](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/math_solver_qwen2.5_lora) |
| **具身智能与机器人应用** | 在云端开展机械臂操作策略训练与离线验证、强化学习机器人避障及机器人仿真，并结合端侧硬件开展部署实践 | [VLA 与 LeRobot 机械臂训练](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ascend_multimodal_practice/04_vla_lerobot)、[智能机器人系统开发](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ai_computing_embedded_system/08_robot_dev) |
| **AI 安全应用** | 开展勒索软件检测、加密恶意流量检测、模型后门检测与防御、人脸伪造生成与检测等实验 | [人工智能安全项目实践](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ai_security_nuist) |

### 1.4 基本概念

| 术语 | 说明 |
|:---|:---|
| **环境** | CANNLab 提供的云端计算单元，包含 CANN 软件栈及开发工具 |
| **镜像（Image）** | 预装好开发环境的模板，包含 CANN 基础包、Python 环境及其他内置工具 |
| **卡时（Card-Hours）** | NPU 算力资源的计量单位。NPU 用量（卡时）= NPU 卡数 × 运行时长（小时）。 |
| **核时（Core-Hours）** | CPU 算力资源的计量单位。CPU 用量（核时）= vCPU 数量 × 运行时长（小时）。 |
| **工作空间** | 挂载在 `/mnt/workspace` 和 `/home` 的持久化存储目录，环境关机后数据保留 |
| **NPU 环境** | 搭载昇腾 NPU 卡的计算环境，支持 A2 和 A3 |
| **950 仿真(CPU)** | 搭载 ARM CPU 的计算环境，可在不依赖实际 NPU 硬件的情况下验证算子逻辑和运行单元测试。创建环境时请选择 CPU 规格。 |

## 2. 快速入门

### 2.1 前提条件

**注册 AtomGit 账号**

1. 访问 [AtomGit 官网](https://gitcode.com)
2. 点击页面右上角 **"注册"** 按钮
3. 选择注册方式：支持手机号、邮箱或微信注册
4. 按提示完成注册流程

**访问环境**

- 如果您的开发习惯是在浏览器 IDE 中在线开发（如 Code Server），建议提前安装Chrome 浏览器。
- 本地开发仅支持 VS Code，请提前安装。

### 2.2 操作步骤

#### 2.2.1 创建环境

1. 进入 CANN 开源组织 https://gitcode.com/cann
2. 点击导航栏中的 **CANNLab** 页签后，正式进入 CANNLab 主页

   ![CANN 开源组织](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/01_cannlab_portal_v2.png)

3. 在左侧导航栏选择 **我的环境**，点击 **新建环境**。

   ![“我的环境”页面右上角的“新建环境”按钮](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/02_cannlab_create_v2.png)

4. 选择 **NPU A2** 或 **NPU A3**，填写 **实例名称**，然后选择模板和 NPU 规格。A2 8 卡无需白名单，A3 8 卡需先加入白名单（见 3.1.3 节）。

   实例名称只能包含字母、数字和下划线，不能以数字开头，长度不超过 15 个字符，例如 `A2_demo`。

   ![新建环境时选择环境类型、模板和 NPU 规格](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/03_cannlab_createnpuenv_v2.png)

5. 核对配置信息，确认创建环境。NPU 环境创建后会自动启动。您可以在 **我的环境** 页面执行开机、关机、重启、连接、升级 CANN 包和删除操作。

   ![运行中的 NPU 环境及右侧的“关机”“连接”和“更多”操作](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/04_cannlab_trnon_connectenv_v2.png)

如需创建 CPU 环境，请在第 4 步选择 **CPU**，填写实例名称并选择相应的模板和 CPU 规格，然后确认创建。

#### 2.2.2 使用环境

环境创建成功后，点击 **"连接"**，选择一种连接方式：

| 方式 | 适用场景 | 说明 |
|:---|:---|:---|
| **Web IDE** | 轻量开发、跨设备使用 | 浏览器直接打开，无需安装任何软件 |
| **Visual Studio Code（本地）** | 高强度开发，或偏好使用本地编辑器 | 需安装连接云端开发环境的插件 |

![连接环境](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/05_cannlab_connectenv_v2.png)

##### 2.2.2.1 WebIDE 连接

1. 点击 **连接**，然后选择 **Web IDE**
2. 等待页面加载完成，即可进入浏览器内 IDE
3. 连接成功后，展示如下：

   ![WebIDE 连接成功页面](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/06_webide_connected.png)

> **说明**
>
> - 推荐使用 Chrome 浏览器
> - WebIDE 支持同时开启最多 **3 个**独立工作窗口，但不推荐开启多个工作窗口
> - 如遇页面卡住或连接断开，请先检查本地网络和环境状态，再尝试重新连接。若仍无法连接，请参见 5.2 节。

##### 2.2.2.2 本地 VS Code 连接

1. 点击 **连接**，然后选择 **Visual Studio Code（本地）**
2. 首次从 CANNLab 网页跳转到本地 VS Code 时，如果 **CANNLab Dev Space** 或 **Remote - SSH** 扩展尚未安装，VS Code 会提示安装。只需按提示同意安装，VS Code 就会自动安装缺少的扩展。
3. 在 VS Code 左侧活动栏中点击 **CANNLab Dev Space** 图标，点击 **登录**，然后在浏览器中使用 AtomGit 账号完成授权。

   ![VS Code 插件登录界面](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/07_vscode_login.png)

4. 在环境列表中找到要连接的运行中环境，点击右侧的插头图标（**在当前窗口中连接**）发起连接。

   ![VS Code 远程连接](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/08_vscode_connect.png)

5. 连接时，按 VS Code 显示的提示操作：

   - 如果提示选择远程主机的平台，请选择 **Linux**。
   - 如果提示是否信任该文件夹，请仅在确认文件夹来源和内容可信后选择信任。否则，请保持受限模式。

6. 连接成功后，即可看到如下窗口：

   ![VS Code 连接成功窗口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/09_vscode_connected_v2.png)

### 2.3 验证结果

通过 WebIDE 或 VS Code 连接成功后，在终端中验证环境。

**仅在 NPU 环境中**执行以下命令查看 NPU 信息。使用 950 仿真(CPU) 环境时，请跳过此步骤。

```bash
npu-smi info
```

**NPU 环境和 950 仿真(CPU) 环境**均可执行以下命令，查看 CANN 环境变量和镜像版本。

```bash
# 查看 CANN 环境变量
env | grep ASCEND

# 查看镜像版本
cat /home/developer/image-version.txt
```

## 3. 用户指南

### 3.1 环境申请

#### 3.1.1 环境提供的算力规格

| 资源类型 | 芯片型号 | 规格选项 | 初始算力额度 | 说明 |
|:---|:---|:---|:---|:---|
| **NPU (A2)** | 昇腾 A2 | 1卡：16vCPUs/32GiB | 100 卡时（与 A3 共享） | 通用 NPU 算力 |
| | | 1卡：32vCPUs/32GiB | | |
| | | 8卡：192vCPUs/1536GiB | | 无需白名单，可直接选择 |
| **NPU (A3)** | 昇腾 A3 | 1卡：40vCPUs/240GiB | 100 卡时（与 A2 共享） | 高配 NPU 算力 |
| | | 8卡：320vCPUs/1920GiB | | 需加入白名单（[申请入口](https://gitcode.com/cann/infrastructure/issues)，见 3.1.3 节） |
| **CPU (ARM)** | 鲲鹏 | 16vCPUs/32GiB | 720核时 | 仅支持 ARM，不支持 x86 |
| | | 32vCPUs/64GiB | | |

#### 3.1.2 使用规则

**NPU 环境：**

- A2 和 A3 环境共享总计 100 卡时的初始额度。卡时耗尽后，环境将**自动关机**并释放资源。
- 算力消耗以卡时为单位。例如，100 卡时的额度可供 8 卡环境运行最多 12.5 小时。
- 卡时不足时，可通过参与 CANN 社区任务赚取积分兑换算力（100 积分 = 1 卡时）

**CPU 环境：**

- 总计 720 核时，核时消耗完将**自动关机**并释放资源
- 算力消耗以"核时"为单位，如创建 16vCPUs 环境，最多可用 45 小时

> **关机与删除：** NPU 和 CPU 环境开机后分别消耗卡时和核时。暂时不用时，请保存工作并及时关机。删除环境后，所有数据都将无法恢复。请确认不再需要该环境并备份重要数据后，再删除环境。
>
> **额度耗尽后的数据保留：** 卡时或核时耗尽触发自动关机后，`/mnt/workspace` 和 `/home` 中的数据会保留，非持久化目录中的数据会被清除。
>
> **注意：** CANNLab 的 CPU 和 NPU 环境均不支持 Docker in Docker（DinD），即不支持在环境内启动 Docker 服务并运行其他容器。请直接在 CANNLab 环境中编写、编译和调试代码。

#### 3.1.3 环境申请限制

- NPU 和 CPU 资源**可各申请一个**。
- **A2 8 卡**：无需白名单，可在「新建环境」页面直接选择。
- **A3 8 卡**：需先加入白名单，开通后方可选择。用积分兑换卡时不会开通 A3 8 卡权限。
- **申请或反馈**：如需申请 A3 8 卡白名单，或遇到规格缺失、无法选择等问题，请在 [cann/infrastructure](https://gitcode.com/cann/infrastructure/issues) 新建 Issue，选择「CANNLab资源规格与白名单申请」模板，填写芯片型号、当前可选规格、使用场景和预计卡时。
- **任务和赛事用卡**：开源任务验收请联系华为方运营接口人登记，赛事用卡请先联系赛事运营团队。
- A2 和 A3 之间不支持直接切换。如需切换，请先备份重要数据，再关机并删除当前环境，然后创建所需类型的环境。
- **注意：环境删除时，`/mnt/workspace` 和 `/home` 数据不会保存**

#### 3.1.4 闲时环境自动关机

**闲时判定机制**

支持闲时自动关机的 CANNLab 镜像内置闲时检测功能，每个实例独立运行一个检测进程。该进程综合分析当前实例中的 VS Code 和 WebIDE 操作、CPU 负载、NPU 任务运行情况以及代码编译、文件下载等活动，判断该实例是否空闲。

**闲时自动关机规则**

使用支持闲时自动关机的镜像时，各类环境按下表中的规则执行。

| 环境类型 | 闲时自动关机规则 |
|:---|:---|
| A2/A3 单卡 NPU 环境 | 持续空闲超过 **30 分钟** 后自动关机。 |
| A2/A3 8 卡 NPU 环境 | **不支持闲时自动关机**，请手动关机。 |
| CPU 环境 | 持续空闲超过 **3 天（72 小时）** 后自动关机。 |

> **注意：** 部分镜像模板暂不支持闲时自动关机功能。为避免持续消耗算力额度，建议在使用结束后及时保存工作并手动关机。

**自动关机后的状态与数据**

- **环境状态**：环境进入“关机”状态，释放算力资源，停止消耗卡时或核时。
- **进程与数据**：关机会中断正在运行的进程。`/mnt/workspace` 和 `/home` 中已保存的数据会保留，其他目录中的数据会被清除。请及时将重要文件保存到上述持久化目录。
- **再次使用**：在 **我的环境** 页面找到对应环境，点击 **开机**，待环境启动后重新连接。

### 3.2 环境管理

CANNLab 环境存在以下状态：

| 状态 | 说明 | 是否消耗算力额度（卡时或核时） |
|:---|:---|:---|
| **运行中** | 环境正在运行，可进行开发操作 | 是 |
| **关机** | 环境已停止，`/mnt/workspace` 和 `/home` 数据保留 | 否 |
| **异常** | 若环境发生故障且 **重启** 可用，请优先尝试重启。若提示算力资源不足，请稍后重试。 | 否 |
| **已删除** | 环境已销毁，数据不可恢复 | - |

**操作说明：**

- **关机**：手动关机、闲时自动关机和额度耗尽触发的自动关机均会释放算力资源，停止消耗卡时或核时。`/mnt/workspace` 和 `/home` 中已保存的数据会保留，非持久化目录中的数据会被清除。闲时自动关机规则见 3.1.4 节。
- **开机**：启动已关机的环境。关机后再开机需要重新分配算力资源。
- **重启**：重启期间保留已分配的算力资源，但会中断正在运行的进程。`/mnt/workspace` 和 `/home` 目录下已保存的数据会保留，非持久化目录中的数据会被清除。请提前将重要数据保存至持久化目录，再在 **我的环境** 页面找到目标环境并选择 **重启**。待环境恢复为 **运行中** 后重新连接。
- **删除**：彻底销毁环境。**删除后所有数据不可恢复**，请提前备份或 Push 代码至 Git 仓库。

### 3.3 环境数据

#### 3.3.1 数据持久化存储

| 目录 | 持久化 | 说明 |
|:---|:---|:---|
| `/mnt/workspace` | ✅ 持久化 | 环境关机后数据保留，环境**删除**后数据清除 |
| `/home` | ✅ 持久化 | 环境关机后数据保留，环境**删除**后数据清除 |
| 其他系统目录 | ❌ 非持久化 | 环境**关机或删除**后数据丢失 |

> **重要提示**
>
> - 请将所有代码工程、数据集、模型文件等重要文件存放于 `/mnt/workspace` 或 `/home` 目录下
> - 环境删除操作不可逆，请提前备份重要数据

#### 3.3.2 文件上传与下载

支持通过 WebIDE 界面或 VS Code 插件直接上传/下载文件。

**WebIDE 上传和下载：**

![WebIDE上传和下载](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/20_webide_upload_download.png)

> 在 WebIDE 中，单文件上传上限为 **50 MB**，下载上限为 **80 MB**。超过限制的文件请通过分片或压缩解压等方式处理。

**VS Code 下载：**

![VS Code 下载](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/21_vscode_download.png)

**VS Code 上传：** 直接把文件拖动到对应目录即可。

### 3.4 代码工程管理

#### 3.4.1 代码自动拉取

在新建环境时，可以**添加预加载代码仓**，在环境创建时，会**自动 clone 该仓库的代码**至 `/mnt/workspace`，无需手动拉取。如果在新建环境时没有添加预加载代码仓，环境创建将不会 clone 任何代码仓。

#### 3.4.2 Git 免密操作

CANNLab 根据绑定的 AtomGit 账号自动配置 SSH 密钥。使用仓库的 SSH 地址时，你可以通过 `git clone` 免密克隆有读取权限的仓库。若对目标分支有写入权限，还可以通过 `git push` 免密推送代码。

#### 3.4.3 切换工程目录

- WebIDE：文件（File）-> 打开项目（Open Project）-> 选择对应仓库目录
- VS Code：文件（File）-> 打开文件夹（Open Folder）-> 选择对应仓库目录

#### 3.4.4 分支管理

当前自动 clone 代码时支持选择一个分支，如后续需其他分支请手动切换。

### 3.5 镜像管理

CANNLab 环境基于预配置的镜像创建，镜像中内置了 CANN 软件包、Ascend C Toolkit 算子开发插件、PyPTO Toolkit、CANNBot 智能编程助手等开发工具。本节介绍如何查看和更新镜像中的组件。

#### 3.5.1 查看当前镜像版本

**方式一：** 在 CANNLab 环境列表页，鼠标移至"模板/规格"查看详情

**方式二：** 在环境内执行命令

```bash
cat /home/developer/image-version.txt
```

#### 3.5.2 镜像版本更新

根据需求选择合适的更新方式：

| 场景 | 操作方式 |
|:---|:---|
| 需要全新环境 | 先备份重要数据，再关机并删除当前环境，然后创建新环境。 |
| 仅升级 CANN 包 | 使用"CANN包升级"按钮 |
| 仅升级算子插件 | 在"扩展"中搜索插件名称更新 |

> **注意：** 暂不支持直接升级镜像。

#### 3.5.3 内置CANN软件包查看与升级

CANN 软件包是昇腾 AI 处理器的核心软件栈，已预装在环境中。

##### 3.5.3.1 查询 CANN 版本

CANNLab 预装的 CANN 位于 `/home/developer/Ascend`。手动安装 CANN 9.0.0 时，root 用户的默认安装目录为 `/usr/local/Ascend`，非 root 用户的默认安装目录为 `${HOME}/Ascend`。以下示例以预装的 CANN 为准。

请查看版本信息文件，确认具体版本号。

```bash
cat /home/developer/Ascend/ascend-toolkit/latest/opp/version.info
```

如需检查当前终端的 CANN 环境变量，请执行以下命令。输出中的路径可能包含 `latest`，因此不能仅凭环境变量确定版本号。

```bash
env | grep ASCEND
```

##### 3.5.3.2 升级 CANN 版本

**方式一：控制台一键升级（推荐）**

1. 在 CANNLab 环境列表，点击 **"CANN包升级"** 按钮
2. 选择可升级的 CANN 包版本（如 9.0.0 正式版、master 分支构建版本）
3. 确认升级结果：

```bash
cd /home/developer/.cann
./manage_cann_pkg.sh --version
```

返回 `task.status = 1` 且 `process = 100%` 表示升级成功。

**方式二：手动安装**

1. 通过 WebIDE 或 VS Code 连接 CANNLab 环境，在远程终端执行 `uname -m`，确认环境的 CPU 架构。
2. 在[昇腾社区 CANN 下载页面](https://www.hiascend.com/zh/cann/download)选择目标版本，获取与 CPU 架构匹配的 Toolkit 安装包。如果需要安装算子包，请选择与目标芯片和 Toolkit 版本匹配的算子包。
3. 将安装包上传到 CANNLab 环境，按目标版本的安装指南安装软件包并配置环境变量。以 CANN 9.0.0 为例，请参见 [CANN 9.0.0 安装指南](https://www.hiascend.com/doc_center/source/zh/CANNCommunityEdition/900/softwareinst/instg/instg_0054.html)。
4. 检查安装信息文件中的 `version` 字段，确认版本号与目标版本一致。以下命令适用于非 root 用户将 CANN 9.0.0 安装到默认目录的情况。如果使用了自定义目录，请将 `${HOME}/Ascend` 替换为实际安装目录。

   ```bash
   cat "${HOME}/Ascend/cann/$(uname -m)-linux/ascend_toolkit_install.info"
   ```

除了 CANN 软件包，镜像中还预装了多种开发辅助工具，用于提升算子开发、性能调优等场景的效率。

#### 3.5.4 内置开发工具

环境中预装了多种开发辅助工具，提升开发效率。

升级方式统一如下：连接到环境后，在左侧栏"扩展"中搜索对应插件名；若搜索到的插件上出现"更新"图标，说明发布了新版本，可在插件详情页面更新版本。为了简化操作，建议在插件详情页面勾选"自动更新"选项，后续插件将静默升级。

##### 3.5.4.1 Ascend C Toolkit（算子开发插件）

预装于云开发环境中，提供：

| 功能 | 说明 |
|:---|:---|
| **工程创建** | 支持 pyasc 算子和标准自定义算子一键新建 |
| **编译与执行** | 可视化编译运行，支持芯片类型配置（A2/A3） |
| **调试** | 支持 DumpTensor 调试，数据落盘与可视化 |
| **异常检测** | 检测代码异常，支持错误定位与跳转 |
| **性能调优** | 性能泳道分析与结果拼图 |
| **精度对比** | DumpTensor 数据可视化精度对比 |
| **单元测试** | 支持对标准自定义算子运行单元测试。 |

**升级方式**

参见本节开头的通用升级说明（在扩展中搜索 "Ascend C Toolkit"）。

##### 3.5.4.2 PyPTO Toolkit

预装于云开发环境中，面向 AI 加速器的高性能编程框架，简化复杂融合算子及模型网络的开发流程。

| 功能 | 说明 |
|:---|:---|
| **Tile 编程模型** | 基于硬件感知数据块（Tile）的编程范式，充分利用 NPU 并行能力 |
| **多层级 IR 编译** | Tensor Graph → Tile Graph → Block Graph → Execution Graph 自动编译优化 |
| **自动代码生成** | 编译生成 PTO 虚拟指令，再编译为目标平台可执行代码 |
| **分层抽象** | 算法开发者用 Tensor 层，性能专家用 Tile 层，系统开发者用 Block 层 |
| **精度验证** | Golden 参考生成、精度对比与定位、二分对比 |
| **性能调优** | 实测性能数据分析、瓶颈定位、迭代优化 |

**适用场景**

- 复杂融合算子开发（如 FlashAttention、MLA 等）
- 大模型算子级实现与优化
- 需要极致性能调优的算子开发

**升级方式**

参见本节开头的通用升级说明（在扩展中搜索 "PyPTO Toolkit"）。

##### 3.5.4.3 CANNBot 智能编程助手

在 CANNLab 中，您可以通过终端或 VS Code 插件使用 CANNBot，用自然语言描述编程需求。

**终端使用方式**

在 CANNLab 环境的终端中使用 CANNBot CLI。登录、新建会话和切换模型等操作请参见 [CANNBot 终端用户指南](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNBot/user-guide/README.md)。

**插件使用方式**

在 VS Code 中，通过 CANNBot Toolkit 插件的图形界面与编程助手交互。安装和使用方法请参见 [CANNBot Toolkit 插件用户手册](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNBot/CANNBot-User-Guide.md)。

**插件升级方式**

参见本节开头的通用升级说明（在扩展中搜索 "CANNBot Toolkit"）。

### 3.6 环境驱动版本查看与升级

#### 3.6.1 查询驱动版本

当前驱动版本为 **25.5.0（A2）、25.5.5（A3）**，路径为 `/usr/local/Ascend/driver`。

```bash
cat /usr/local/Ascend/driver/version.info | grep Version
```

#### 3.6.2 驱动版本升级

暂不支持个人对环境的驱动版本升级，由平台统一规划。

### 3.7 VS Code 连接基本使用

您可以通过本地 VS Code 连接 CANNLab 环境。首次从 CANNLab 网页跳转到本地 VS Code 时，如果 **CANNLab Dev Space** 或 **Remote - SSH** 扩展尚未安装，VS Code 会提示安装。只需按提示同意安装，VS Code 就会自动安装缺少的扩展。

#### 3.7.1 登录 AtomGit 账号

连接环境前，需先登录 AtomGit 账号进行授权。

#### 3.7.2 连接算力环境

点击 CANNLab Dev Space 插件中的环境选项，进行连接。

![连接算力环境](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/08_vscode_connect.png)

#### 3.7.3 主动断开SSH连接

点击 VS Code 左下角的远程连接图标，选择 **关闭远程连接**（Close Remote Connection）。

![断开连接入口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/36_vscode_disconnect.png)

![关闭远程连接](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/22_vscode_close_remote.png)

#### 3.7.4 退出 AtomGit 账号登录

1. 在 VS Code 底部状态栏中，点击显示当前用户名的 **CANNLab Dev Space** 账号入口。

   ![VS Code 底部状态栏中的 CANNLab Dev Space 账号入口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/37_vscode_logout1.png)

2. 在打开的 **AtomGit Dev Space 登录** 页签中，点击 **退出登录**。

   ![AtomGit Dev Space 登录页签中的退出登录按钮](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/38_vscode_logout2.png)

#### 3.7.5 重置云环境的SSH凭据

在 VS Code 的 CANNLab Dev Space 插件中，打开对应环境的菜单，选择「重置 SSH 凭据」。

![重置SSH凭据](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/39_vscode_reset_ssh.png)

## 4. AI 工作台

### 4.1 概述与定位

AI 工作台是 CANNLab 中的 AI 开发工作台。在已连接的 CANNLab 环境里，你可以用自然语言把任务交给 Agent，由它读取代码、修改代码、执行命令，并把文件变更展示给你。

![AI 工作台首页](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/40_ai_workbench_overview.png)

**与 CANNLab 环境的关系**

AI 工作台直接使用 CANNLab 的环境和目录。使用前，先在 CANNLab 创建环境并保持运行；进入工作台后，选择一个 CANNLab 目录作为项目，Agent 的读写和执行都发生在该项目目录里。

**能做什么**

| 能力 | 说明 |
|:---|:---|
| 读代码 | 让 Agent 阅读项目中的代码和文件 |
| 改代码 | 描述修改需求，由 Agent 修改对应文件 |
| 执行命令 | 让 Agent 在环境中执行命令 |
| 查看文件变更 | 查看 Agent 修改了哪些文件、具体改了什么 |

除以上操作外，你还可以选择不同的 Agent，使用技能和工作流完成特定任务。

**界面**

会话界面分为左、中、右三栏，任务输入框位于中间栏底部。

![AI 工作台会话界面：左栏显示项目和会话，中间栏显示对话和底部的任务输入框，右栏显示文件](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/47_ai_workbench_interface.png)

| 区域 | 内容 |
|:---|:---|
| 左侧 | **新会话**、**技能**、**定时任务**；项目与会话列表；**设置** |
| 中间 | 对话区，显示任务和 Agent 的执行过程；底部是任务输入框 |
| 右侧 | **文件**、**变更**、**预览** 三个页签，用于浏览项目文件和查看改动 |

左侧按项目分组，一个项目下可以有多个会话。

**基本概念**

| 概念 | 说明 |
|:---|:---|
| 项目 | 在 AI 工作台中选择的一个 CANNLab 目录；Agent 的读写和执行都发生在该项目目录里 |
| 会话 | 一次连续对话，包含消息、执行过程和文件变更 |
| Agent | 执行任务的 AI 助手，可以在输入框上方选择 |
| 技能 | 可复用的能力包，让 Agent 按特定方法完成某类任务 |
| 工作流 | 把多个步骤或多个 Agent 串起来的预置流程 |
| 子代理 | 主 Agent 为子任务派生的执行者，执行结果显示在对话里 |

### 4.2 前提条件与开通

AI 工作台当前为白名单开放，暂未提供外部自助申请通道。使用前，请确认以下条件：

| 条件 | 说明 |
|:---|:---|
| AtomGit 账号 | 已登录 |
| 白名单 | AtomGit 用户名已加入白名单 |
| CANNLab 环境 | 已创建并处于**运行中** |
| 工作台服务 | 已在环境终端中安装并启动 |

**操作步骤**

1. 登录 AtomGit 账号，确认你的用户名已加入白名单。
2. 进入 CANNLab **我的环境**，创建环境并等待状态变为**运行中**。

   完成后，**我的环境**列表中该环境显示为**运行中**。

   ![CANNLab 我的环境与左侧导航中的 AI 工作台入口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/41_ai_workbench_env_running.png)

3. 连接该环境并打开终端，执行以下命令安装并启动 AI 工作台服务：

   ```bash
   npm install -g cannbot-core && cannbot-core serve
   ```

4. 完成后，终端提示服务已在后台启动。

   ![终端中启动 AI 工作台服务](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/42_ai_workbench_start_service.png)

### 4.3 快速入门

本节用一次真实任务，带你从进入 AI 工作台走到看到第一个执行结果。操作前，请确认 4.2 的前提条件已满足。

1. 在 CANNLab 左侧导航点击 **AI 工作台**。

   ![CANNLab 左侧导航中的 AI 工作台入口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/66_ai_workbench_entry.png)

2. 在首页底部点击 **请选择连接环境**，选择一个**已启动**的环境。

   如果列表中没有已启动的环境，请先到 CANNLab 启动环境，再回到这里。

   ![选择已启动的环境](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/43_ai_workbench_connect_env.png)

3. 点击 **选择项目**，选择一个目录作为项目。

   完成后，底部会显示所选项目的名称。

   ![选择目录作为项目](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/44_ai_workbench_select_project.png)

4. 在输入框上方选择一个 Agent。本节以 **Claude Code** 为例。

5. 在输入框中描述任务。你可以直接复制下面的示例提示词。

   > 简单介绍一下本项目，并生成一份总结。

   点击输入框右下角的发送按钮。页面进入会话后，Agent 开始执行任务。

   ![输入任务并发送](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/45_ai_workbench_first_task.png)

6. 在对话中查看执行过程和结果。本例中，Agent 介绍了项目的用途和目录结构，并生成了总结文件 `PROJECT_SUMMARY.md`。点击右侧的 **变更** 页签，选择该文件即可查看新增内容。

   ![查看执行结果和文件变更](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/46_ai_workbench_task_result.png)

> **说明：** 在首页输入框输入任务会直接开始新会话；在会话中点击左侧 **新会话** 可回到首页输入框。

### 4.4 与 Agent 对话

**选择 Agent**

在输入框上方选择一个 Agent。选中的 Agent 会高亮显示，本节以 **Claude Code** 为例。

**发送任务**

1. 在输入框中用自然语言描述任务。
2. 点击输入框右下角的发送按钮。

完成后，页面进入会话，Agent 开始执行任务。

**查看执行过程**

Agent 执行时，会在对话中列出思考过程和执行步骤，例如执行命令、读取文件。

- 点击 **思考过程** 或执行步骤右侧的箭头，可以展开或收起详情。
- 任务执行期间，输入框右下角会显示停止按钮；需要中止时，点击该按钮。

![任务执行中的执行过程与停止按钮](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/48_ai_workbench_execution_running.png)

**子代理**

主 Agent 可以派生子代理处理子任务。主 Agent 派生子代理时，界面会分为 **主代理** 和 **子代理** 两个面板，子代理的任务和结果显示在 **子代理** 面板中。

![主代理与子代理面板](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/49_ai_workbench_subagent_message.png)

### 4.5 使用技能与工作流

**安装技能**

1. 在左侧导航点击 **技能**。

   ![技能列表](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/50_ai_workbench_skill_list.png)

2. 在技能列表中找到需要的技能，点击卡片右上角的加号；也可以打开技能详情，点击 **安装技能**。

   ![点击卡片右上角的加号安装技能](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/54_ai_workbench_skill_install.png)

3. 安装完成后，技能会出现在 **我的** 中。

**上传技能**

1. 在 **技能** 页右上角点击 **添加技能**。
2. 在弹出的 **上传技能** 窗口中选择上传方式：
   - **本地上传**：拖入或选择技能包，点击 **下一步**，按提示完成文件预览和基本信息。
   - **代码仓导入**：在“从 GitCode 导入”区域填写 AtomGit 公开仓库的地址，点击 **读取仓库**，按提示预览文件并填写基本信息。

   ![本地上传技能包](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/55_ai_workbench_skill_upload_local.png)

3. 上传完成后，技能会出现在 **我的** 中，可以直接使用；提交审核并批准后，其他用户也能使用。

> **说明**
> 新技能先以私有状态上传，审核通过后才会公开。

**使用技能**

在 **我的** 中找到已安装的技能，点击卡片上的圆圈加号（在对话中使用）；也可以打开技能详情，点击 **在对话中使用**。

![已安装技能详情页的“在对话中使用”按钮](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/57_ai_workbench_skill_detail.png)

完成后，页面会回到首页，输入框中会选中该技能。

![输入框中已选中技能](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/51_ai_workbench_skill_selected.png)

**使用工作流**

1. 在首页点击一个工作流卡片，打开 **工作流详情**。
2. 查看工作流包含的 Agent 和 Skill，然后点击 **在对话中使用工作流**。

   完成后，输入框中会选中该工作流。

   ![工作流详情](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/52_ai_workbench_workflow_detail.png)

3. 输入任务并发送，工作流开始运行。会话顶部会显示工作流名称，对话中显示执行步骤。

   ![工作流运行中](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/53_ai_workbench_workflow_running.png)

**在对话中选择**

除了从技能页和工作流详情中选择，也可以直接在输入框中输入 `/`，从弹出的列表中选择技能或工作流。选中后，技能或工作流会显示在输入框中；继续输入任务并发送即可。

### 4.6 查看文件与变更

在会话右侧，可以通过 **文件**、**变更** 和 **预览** 页签查看项目文件与 Agent 的改动。

**查看文件**

1. 点击右侧的 **文件** 页签。
2. 在文件树中展开目录，点击文件。
3. 在 **文件** 页签中直接查看文件内容。点击右上角的放大图标可放大查看，点击 **文件列表** 可返回文件树。

在 **按文件名搜索** 中输入文件名，可以快速定位文件。如果文件列表没有及时更新，点击右上角的 **刷新**。

![右侧文件树](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/58_ai_workbench_file_tree.png)

**预览 HTML 和图片**

**预览** 页签仅支持 HTML 文件和图片。在 **文件** 页签中打开这类文件后，点击预览按钮即可切换到 **预览** 页签。查看普通文本或代码时，直接在 **文件** 页签中阅读即可。各类文件的大小限制见 4.7 节。

**查看变更**

1. 点击右侧的 **变更** 页签。
2. **变更** 页签会先列出当前 Git 工作区中的变更文件；选择一个文件。
3. 右侧会显示该文件的行级对比：绿色为新增，红色为删除，顶部显示新增和删除行数；点击右上角的放大图标可以放大查看。

点击顶部的 **变更列表**，可以返回变更文件列表。

### 4.7 约束与限制

AI 工作台会根据所选 CANNLab 环境的规格自动选择资源限制档位，无需手动设置。

**档位与环境规格**

| 档位 | 适用环境规格 |
|:---|:---|
| s | CPU 16vCPUs/32GiB；NPU A2 1卡 16vCPUs/32GiB |
| m | CPU 32vCPUs/64GiB；NPU A2 1卡 32vCPUs/32GiB |
| l | NPU A3 1卡 40vCPUs/240GiB |
| xl | NPU A2 8卡 192vCPUs/1536GiB；NPU A3 8卡 320vCPUs/1920GiB |

其他规格按 vCPU 和内存自动匹配，低于 m 档阈值的规格使用 s 档。

**分档并发限制**

| 限制项 | s | m | l | xl |
|:---|:---|:---|:---|:---|
| 同时存活的会话 | 6 | 8 | 12 | 20 |
| 同时执行的顶层对话 | 3 | 4 | 6 | 8 |
| 单个父 Agent 的子代理 | 4 | 4 | 6 | 8 |
| 全局同时运行的子代理 | 4 | 6 | 8 | 12 |
| 子代理层级 | 2 | 2 | 2 | 2 |
| 同时上传文件数 | 2 | 2 | 4 | 4 |

同时存活的会话包含空闲会话和子代理；超过同时执行的顶层对话上限时，新任务会提示环境繁忙。

**通用限制**

| 限制项 | 限制值 | 说明 |
|:---|:---|:---|
| 数据目录总配额 | 每个环境 30 GB | 包含上传 10 GB、技能 10 GB、日志 500 MB |
| 单文件上传 | 8 MB | |
| 文件内容查看 | 文本和代码 2 MB，图片 8 MB，其他二进制文件 4 MB | 单个文件超过对应上限时，浏览器不显示其内容 |
| **预览** 页签 | 仅支持 HTML 文件和图片 | 从 **文件** 页签点击预览按钮进入，操作见 4.6 节 |
| 磁盘剩余空间 | 低于 10 GB | 拒绝新的上传、技能安装或大文件写入 |
| 空闲会话回收 | 5 分钟 | 子代理完成后立即回收 |
| 白名单 | 按 AtomGit 用户名开通 | 暂未提供外部自助申请通道 |

同一环境下的多个页签共享上述并发配额。

> **说明**
> 上传、技能和日志的配额包含在数据目录总配额内，不是额外叠加；以上为当前版本的默认限制，后续可能调整。

## 5. 常见问题

### 5.1 创建环境类问题

#### Q1：创建环境时提示资源不足

**【解决思路】** 当前资源池已无可用资源，请更换算力规格重试。

### 5.2 WebIDE 连接类问题

#### Q1：WebIDE 间歇性提示“网络不稳定，webide恢复中，请稍后（28秒）”

使用 WebIDE 过程中，页面间歇性出现以下错误：

![网络不稳定提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/10_webide_network_unstable.png)

**【问题原因】**
网络不稳定，导致 WebIDE 客户端与服务端的连接断开。

**【解决思路】** 请按以下步骤检查网络连接。

- 如果使用了代理或 VPN，**请暂时关闭后重试**，确认连接是否恢复。
- 尝试更换网络环境（如从 Wi-Fi 切换到有线网络，或切换到手机热点测试）
- 尝试更换浏览器打开 WebIDE，推荐使用 Chrome
- 如果以上方法均无法解决，请通过[问题反馈](https://gitcode.com/org/cann/cannlab/docs/issue-feedback)提交当前页面的 URL 和报错截图。

#### Q2：使用过程中，页面突然提示："WebIDE环境准备中，大约需要1-2分钟，请您耐心等待"

![WebIDE环境准备中](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/11_webide_preparing.png)

**【可能原因】**
高负载任务可能耗尽 CPU 或内存资源，导致 `codearts-server` 进程退出，WebIDE 无法连接。

**【问题排查】**

先检查本地网络，并在 **我的环境** 页面确认环境处于 **运行中** 状态。若环境已关机或状态异常，请按 3.2 节的说明处理后重试。

如果页面仍停留在准备状态，请按 F12 打开浏览器开发者工具，选择 **Network** 页签，按 F5 刷新页面，检查 `shim` 请求是否一直处于 `Pending` 状态。

![shim接口pending状态](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/12_webide_network_pending.png)

尝试使用 VS Code 连接同一环境。如果 VS Code 也无法连接，请跳过下方的服务进程检查，按 5.3 节 Q2 中“WebIDE 和 VS Code 均无法连接”的步骤排查。

如果 VS Code 连接成功，请在远程终端中执行以下命令，检查 WebIDE 服务进程：

```bash
ps -ef | grep '[c]odearts-server'
```

- 如果命令没有输出且未显示错误，说明未找到 `codearts-server` 进程。请按下方任一方法恢复服务。
- 如果服务进程仍在运行，请勿重复启动。若 WebIDE 仍无法连接，请通过[问题反馈](https://gitcode.com/org/cann/cannlab/docs/issue-feedback)提交脱敏后的页面 URL 和报错截图。

**【恢复手段】**

- 方法一：在 VS Code 的远程终端中手动启动服务。

  ```bash
  ~/codearts/bin/codearts-server --without-connection-token --locale zh-cn --port 8888 --host 127.0.0.1 >~/code-server.log 2>&1 &
  ```

  再次执行上面的进程检查命令。确认 `codearts-server` 进程正在运行后，刷新 WebIDE 页面。如果进程未启动，请查看启动日志 `~/code-server.log`。

- 方法二：如果环境支持 **重启**，请先保存工作，再按 3.2 节的说明重启环境。待服务启动后，重新连接 WebIDE。

**注意：** 重启环境会中断正在运行的进程，`/mnt/workspace` 和 `/home` 目录下已保存的数据会保留，非持久化目录中的数据会被清除。请提前将重要数据保存至持久化目录。

#### Q3：WebIDE 提示网络连接不稳定或连接被抢占

**网络连接不稳定**

![网络连接不稳定](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/14_webide_conn_error.png)

1. 检查本地网络连接，网络恢复稳定后点击 **重新连接**。
2. 如果仍无法连接，请退出 AtomGit 账号并重新登录，然后重新进入 CANNLab 并连接 WebIDE。

**连接被抢占**

![WebIDE 连接被抢占提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/13_webide_preempted.png)

单个实例最多支持 3 个 WebIDE 窗口，超过 3 个窗口同时打开时会出现该提示。

检查是否有多个浏览器窗口或标签页连接到同一环境。保存工作后，关闭不再使用的 WebIDE 窗口或标签页，在保留的窗口中点击 **重新连接**。

如果按对应步骤操作后仍无法连接，请通过[问题反馈](https://gitcode.com/org/cann/cannlab/docs/issue-feedback)报告故障。

### 5.3 VS Code 连接类问题

#### Q1：VS Code 断连后如何重连？何时需要通过 AtomGit 重新授权？

CANNLab Dev Space 的 **24 小时** 闲时限制仅适用于插件的登录状态。即使插件仍处于登录状态，网络中断或环境关机也会导致 SSH 连接断开。

1. **检查环境状态**。在 CANNLab 的 **我的环境** 页面查看环境是否正在运行。如果环境因空闲自动关机，请点击 **开机**，待环境启动后再连接。闲时自动关机规则见 3.1.4 节。
2. **恢复 SSH 连接**。如果环境正在运行，请检查电脑是否刚从休眠中恢复、网络或代理连接是否稳定，然后在 CANNLab Dev Space 中重新连接该环境。
3. **按提示重新授权**。插件连续 24 小时无操作后会自动退出登录。如果重连时提示登录，请使用 AtomGit 账号重新登录并授权。如果仅空闲 2 小时就需要重新登录，请检查插件是否有可用更新。旧版本的闲时限制为 2 小时。

#### Q2: VS Code 无法连接排查思路

**【问题现象】** VS Code 无法连接到 CANNLab 环境

![WebSocket 连接失败提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/15_vscode_websocket_error.png)

![WebSocket 连接握手超时提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/16_vscode_websocket_error2.png)

**【解决思路】**

先检查本地网络，并在 **我的环境** 页面确认环境处于 **运行中** 状态。若环境已关机或状态异常，请按 3.2 节的说明处理后重试。然后尝试使用 WebIDE 连接同一环境。

**WebIDE 和 VS Code 均无法连接**

1. 如果环境仍无法访问且 **重启** 可用，请在确认可以中断当前任务后，按 3.2 节的说明重启环境。若已尝试重启，无需重复操作。
2. 待环境恢复为 **运行中** 后，分别重试 WebIDE 和 VS Code。若两者仍无法连接或环境无法恢复，请通过[问题反馈](https://gitcode.com/org/cann/cannlab/docs/issue-feedback)提供环境状态、页面 URL、报错截图及可获取的日志。提交前请按 6.1 节的说明脱敏。

**仅 VS Code 无法连接**

1. 首次连接时，请按 2.2.2.2 节检查 CANNLab Dev Space 和 Remote - SSH 扩展的安装及授权。若此前连接成功，请先关闭远程连接（见 3.7.3 节），再重新连接。
2. 如果仍无法连接，请在本地 VS Code 中按 `F1` 打开命令面板，执行 `Remote-SSH: Show Log`，复制本次连接失败时的错误日志。
3. 可尝试重新安装 Remote - SSH 扩展，确认扩展已启用后再连接。
4. 如果问题仍未解决，请按 6.1 节的说明对日志脱敏，再通过[问题反馈](https://gitcode.com/org/cann/cannlab/docs/issue-feedback)提交相关日志，并说明 WebIDE 可以连接同一环境。

#### Q3: Could not establish connection（多台电脑同时连接）

**【问题现象】** 环境连接成功后，SSH 连接中断并反复重连。

![连接错误提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/17_vscode_connect_err_1.png)

日志报错：`ssh: connect to host 127.0.0.1 port 20022: Connection refused`

![日志报错](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/18_vscode_connect_err_2.png)

**【可能原因】** 多台电脑同时通过 CANNLab Dev Space 连接同一环境时，SSH 连接可能中断或反复重连。仅凭 `Connection refused` 无法确定是否存在多台电脑同时连接的情况。

**【解决思路】** 如果其他电脑也连接了该环境，请在其他电脑上关闭远程连接（见 3.7.3 节），仅在当前电脑上重新连接。如果没有其他电脑连接，或断开其他连接后问题仍然存在，请按本节 Q2 排查。

#### Q4: Could not establish connection（Bad permissions）

**【问题现象】**
日志报错：`Bad permissions. Try removing permissions for user: \Everyone (S-1-1-0) on file C:/Users/xxxxx/.ssh/config`

**【解决思路】**

1. 在本地 VS Code 中，点击左下角的齿轮图标，打开**设置**。
2. 在**用户**设置中搜索 `@id:remote.SSH.configFile`，找到 **Remote.SSH: Config File**。
3. 对照报错日志中的文件路径，确认 VS Code 使用的是 CANNLab Dev Space 生成的 SSH 配置文件。
   - 如果路径不符，请在该设置项中填写正确的绝对路径，然后重新连接。例如，Windows 用户可填写 `C:\Users\xxx\.atomgitdevenv\.ssh\config`，将 `xxx` 替换为本机用户名。
   - 如果路径正确但仍提示 `Bad permissions`，请检查日志中所列文件的访问权限。

![设置路径](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/19_vscode_settings.png)

### 5.4 其它问题

#### Q1：编译算子时提示找不到头文件

**【解决思路】** 根据编译时要使用的 CANN 版本，在当前终端中选择以下一种方式加载环境变量，然后在同一终端中重新编译。

**使用 CANNLab 预装的 CANN**

```bash
source /home/developer/Ascend/ascend-toolkit/set_env.sh
```

**使用手动安装的 CANN**

请按实际安装路径加载对应版本的 `set_env.sh`。以下命令适用于非 root 用户将 CANN 9.0.0 安装到默认目录的情况。

```bash
source "${HOME}/Ascend/cann/set_env.sh"
```

#### Q2：找不到代码工程目录

**【排查步骤】**

1. 在环境终端中执行 `ls /mnt/workspace`，查看是否存在目标仓库的目录。
2. 如果目录不存在，请确认创建环境时是否将目标仓库添加为预加载代码仓（见 3.4.1 节）。
   - **未添加**：环境不会自动拉取该仓库。执行 `cd /mnt/workspace`，然后使用 `git clone` 和仓库的 SSH 地址手动克隆代码（见 3.4.2 节）。
   - **已添加**：请检查仓库地址是否正确，并确认当前账号有该仓库的读取权限。如果地址和权限均无误，但代码仍未自动拉取，请通过[问题反馈](https://gitcode.com/org/cann/cannlab/docs/issue-feedback)提交 Issue。

## 6. 问题反馈

### 6.1 问题反馈

> **提交前请先脱敏。** 请检查问题描述、页面 URL（包括查询参数）、截图和日志，删除或遮盖访问令牌、密码、私钥、会话 Cookie 和个人信息。仅提交排查问题所需的内容。

| 用户类型 | 反馈方式 |
|:---|:---|
| **社区用户** | 欢迎向 [cann/infrastructure](https://gitcode.com/cann/infrastructure/issues) 仓库提交 Issue |

> **注意：** CANN 开源仓自身的问题（如 ops-math、mindspore 等），请提至对应仓库。

## 7. 约束与限制

### 7.1 约束与限制

| 约束项 | 说明 |
|:---|:---|
| **浏览器** | 推荐使用 Chrome 最新版，不支持 Firefox |
| **用户权限** | 操作用户为 `developer`，不支持直接使用 `root` 登录。可通过 `sudo` 命令切换到 `root` 权限 |
| **容器使用** | 不支持在 CANNLab 环境内启动 Docker 服务并运行其他容器（Docker in Docker，简称 DinD） |
| **NPU 资源** | NPU 和 CPU 资源可各申请一个，不支持直接切换资源类型 |
| **镜像升级** | 暂不支持直接升级镜像。请先备份重要数据，再关机并删除当前环境，然后使用目标镜像创建新环境。 |
| **驱动升级** | 暂不支持个人环境的驱动版本升级，由平台统一规划 |
| **文件大小** | 在 WebIDE 中，单文件上传不超过 50 MB，单文件下载不超过 80 MB |
| **WebIDE 多窗口** | 同一环境最多同时开启 3 个 WebIDE 工作窗口，超出会提示 Connection preempted |
| **环境协同** | 环境协同最多支持 5 人同时使用 |
| **插件空闲退出** | 本地 VSCode 插件闲时未操作 24 小时自动退出，需重新登录授权 |
| **闲时自动关机** | 对于支持闲时自动关机的镜像，单卡 NPU 环境持续空闲超过 30 分钟、CPU 环境持续空闲超过 3 天（72 小时）后自动关机。8 卡 NPU 环境不支持闲时自动关机。具体规则见 3.1.4 节。 |
| **多机连接** | VSCode 不支持多台电脑同时连接同一环境 |
| **NPU 型号切换** | A2 和 A3 之间不支持直接切换。如需切换，请先备份重要数据，再关机并删除当前环境，然后创建所需类型的环境。 |

> **说明：** 以上约束可能随平台版本更新而调整，请关注 CANN 社区动态获取最新信息。

## 8. 附录

### 8.1 附录

- **CANN 开源仓库**：https://gitcode.com/cann
- **infrastructure 仓库**（社区基础设施与会议信息）：https://gitcode.com/cann/infrastructure

> 如有本文档未覆盖的问题，欢迎通过上述渠道反馈，我们将持续完善文档内容。

## 9. 版本历程

### 9.1 版本历程

#### 2026年11月

- **[2026/11/09]** 1107版本发布，主要特性有：
  - 环境管理支持“重启”功能：重启期间资源不释放，环境状态"异常"后秒级自助恢复
  - 环境管理提供环境“协同”功能：支持通过WebIDE接入进行环境分享、协同使用，最多可支持5人
  - 新增镜像内闲时检测功能。使用支持该功能的镜像时，每个实例通过独立运行的检测进程判断自身是否空闲。CPU 环境持续空闲超过 3 天、单卡 NPU 环境持续空闲超过 30 分钟时，自动关机。
  - 镜像内新增“CANN Resource Monitor”插件：针对环境容器CPU、内存、磁盘进行监控，超过阈值时弹窗提醒，防止资源过载导致环境异常
  - 镜像内优化WebIDE环境中CANNWork、Ascend C Toolkits等插件下载慢的问题，实现分钟级更新
  - 镜像内限制WebIDE环境单文件上传与下载的大小（下载最大支持80M、上传最大支持50M）

#### 2026年10月

- **[2026/10/20]** 1030版本发布，主要特性有：
  - 超级入口：内置[cann-judge](https://cannjudge.cn/home)入口，提供赛训一体功能，支持在本平台进行cann-judge算子开发题目练习
  - 使用支持闲时自动关机的镜像时，单卡 NPU 环境持续空闲超过 30 分钟后自动关机。

#### 2026年9月

- **[2026/09/30]** 930版本发布，主要特性有：
  - 超级入口：内置[cann-learning-hub](https://gitcode.com/cann/cann-learning-hub)，提供学训一体功能，支持在本平台运行教程

#### 2026年8月

- **[2026/08/31]** 830版本发布，主要特性有：
  - 新增分设镜像：一个CPU+一个NPU环境，数据互通共享，CPU开发，NPU验证
  - 950 仿真(CPU) 环境的默认用户由 `root` 改为 `developer`。
  - 镜像能力增强：①新增内置triton-ascend和tilelang的whl包；②内置开发插件升级；③ Git免配置优化：~/.gitconfig内置user.name，user.email信息
- **[2026/08/03]** CANNLab新版本全面上线开放：
  - 一账到底：使用 GitCode 账号即可直接使用 CANNLab，无需单独登录华为云。
  - 全新体验优化：CANN首页增加"CANNLab"入口进入环境，上线"帮助文档"
  - VS Code 连接：升级至CANNLab Dev Space插件

#### 2026年7月

- **[2026/07/22]** NPU单卡和CPU镜像能力增强：新增内置Jupyter功能，支持notebook运行
- **[2026/07/04]** A3 NPU 环境驱动 HDK25.5.5 升级，主要修复A3图模式掉卡问题，修复dvpp文件访问导致的容器重启问题

#### 2026年6月

- **[2026/06/24]** NPU和CPU镜像包更新，支持 `/mnt/workspace`、`/home` 目录持久化，挂盘大小 200G；支持"CANN包升级"功能
- **[2026/06/12]** 5月版本发布：
  - 新增特性：支持 `/mnt/workspace`、`/home` 目录持久化，挂盘大小都是 200G
  - 问题修复：修复 codearts-server 进程被 kill 导致 WebIDE 页面无法进入的问题
  - 其它：内置 pre-commit 用于支持代码规范检查诉求；升级 torch_npu 版本修复问题

#### 2026年5月

- **[2026/05/15]** 支持 GitCode 账号和华为云账号绑定，一次绑定后续可以免登录华为云账号

#### 2026年4月

- **[2026/04/30]** 4月版本发布，主要特性有：
  - 镜像包升级，支持 CANN 9.0.0 正式版本
  - 镜像内置 nnal 包，新增安装 gcc-13 版本
- **[2026/04/21]** 支持 A3 环境和 950 仿真(CPU) 环境，内置算子开发插件 huawei-op-devtools-vscode-plugin 更新到 1.2.9 版本
- **[2026/04/14]** CANNLab 3月版本发布，主要特性有：
  - 镜像包升级，内置 npm、tmux 工具
  - 新增"CANN包升级"功能
  - 新增 GitCode 仓权限授权机制：基于 GitCode 账号绑定自动完成环境的 git ssh 公私钥配置，支持通过 SSH 免密克隆仓库和推送代码
  - 【本地 VS Code 使用场景】Huawei Developer Space 插件发布 1.3.0 版本，已知问题修复
  - 【算子开发插件】huawei-op-devtools-vscode-plugin 插件发布 1.2.7 版本

#### 2026年3月

- **[2026/03/23]** 2月版本发布，主要特性有：
  - 镜像包升级，并修复 git 配置、新增 liblzma-dev 系统包、升级 pip 等问题
  - 【算子开发插件】内置算子开发插件（Huawei OP DevTools）发布 1.2.5 版本
  - 【本地 VS Code 使用场景】Huawei Developer Space 插件发布 1.2.1 版本，优化本地 VS Code 连接算力平台时，闲时未操作时长从 2 小时延长至 24 小时

#### 2026年2月

- **[2026/02/14]** 支持不同镜像版本选择、镜像包内置 opencode
- **[2026/02/09]** 正式版面向 CANN 社区开放，访问 CANNLab 无需加入内测白名单。A2 和 A3 的 8 卡申请条件不同，当前要求见 3.1.3 节。

#### 2026年1月

- **[2026/01/30]** 1月公测版本上线，具备数据持久化能力、限时总计 100 卡时、支持本地 VS Code（仅限蓝区便携使用），同时优化：
  - 登录验证时询问"是否开启双重验证"，可设置 30 天内免提醒
  - 支持 WebIDE 多窗口作业（支持最多 3 个）

#### 2025年12月

- **[2025/12/15]** 内测版本上线，GitCode 开放"云开发"入口，白名单开放内测
