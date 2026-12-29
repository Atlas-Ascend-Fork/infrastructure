## 1.1 Overview

CANNLab is a one-stop cloud development platform launched by the CANN community, providing NPU computing resources. The platform targets scenarios such as operator development, model training and inference, and AI application development within the CANN ecosystem, offering developers an **out-of-the-box** cloud development environment.

Developers do not need to install the CANN toolchain locally. They can access the platform through the CANN open-source repository entry on [AtomGit](https://gitcode.com/cann) and apply for computing resources on demand. Develop in WebIDE or connect remotely using a local installation of Visual Studio Code (VS Code).

## 1.2 Product Features

| Feature | Description |
|:---|:---|
| **Zero-configuration development environment** | Pre-installed with WebIDE, Git, CANN base package (currently v9.0.0 official release), and operator development plugins; ready to use out of the box |
| **Multiple compute specifications** | Supports Ascend A2 and A3 compute environments and 950 simulation (CPU) environments |
| **Dual connection methods** | Supports WebIDE (used directly in the browser) and local VS Code Remote-SSH remote connection |
| **Data persistence** | Persistent directories `/mnt/workspace` and `/home` retain data after the environment shuts down, protecting code and data |
| **Free compute quota** | Developers receive an initial quota of 100 free card-hours and can redeem points for additional card-hours. |
| **Toolchain integration** | Built-in tools include the Ascend C Toolkit plugin for operator development, PyPTO Toolkit, and the CANNBot AI coding assistant. |

## 1.3 Application Scenarios

**Scenario 1: Ascend Operator Development**

When creating an NPU instance, choose a template from the `cann_9.0.0_py3.11_(A2/A3)_${version}` or `cann_9.1.0_py3.11_(A2/A3)_${version}` series. Use the preinstalled CANN environment and Ascend C Toolkit plugin to develop, compile, debug, and tune custom Ascend C operators in the cloud. For both standard custom operators and pyasc operators, you can create and compile operators, detect anomalies, and analyze performance.

**Scenario 2: Model Training and Inference**

When creating an NPU instance, choose a template from the `cann_9.0.0_py3.11_(A2/A3)_${version}` or `cann_9.1.0_py3.11_(A2/A3)_${version}` series. For A3 instances, you can also select the `cann_9.1.0_py3.12_A3_for_ai_open_${version}` template. Use A2 or A3 NPUs to perform supervised fine-tuning (SFT) on lightweight large language models, deploy them for inference, and evaluate their performance.

| Training and Inference Area | Hands-on Tasks | Tutorials and Examples |
|:---|:---|:---|
| **Model training basics** | Load the MNIST handwritten digit dataset, build and train a classifier, evaluate it, and view training curves in SwanLab. | [Getting Started with Model Training on MNIST](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/mnist) |
| **Supervised fine-tuning (SFT) for large language models** | Fine-tune Qwen3-1.7B to play Wordle. Explore SFT principles, TorchTitan, and FSDP. Configure the data and training settings, run baseline training, and compare inference results before and after fine-tuning. | [Supervised Fine-Tuning for Wordle](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/sft_training_pipeline) |
| **Domain-specific fine-tuning** | Apply full-parameter fine-tuning and parameter-efficient fine-tuning with LoRA to medical question answering and math problem solving. Monitor training, save the models, and verify inference results. | [Fine-Tuning Qwen3 for Medical Question Answering](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/qwen3_medical_sft), [Fine-Tuning Qwen2.5 with LoRA for Math Problem Solving](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/math_solver_qwen2.5_lora) |
| **Reinforcement learning (RL)** | Train an agent to play multiple turns of Wordle using verl, vLLM-Ascend, and GRPO. Design rewards, monitor training metrics, tune hyperparameters, and analyze training stability. | [Hands-on Reinforcement Learning with Wordle](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/rl_training_pipeline) |
| **Training performance optimization** | Integrate fused operators, optimize standard and variable-length attention, and apply sequence packing. Analyze communication in FSDP, tensor parallelism, and context parallelism. Compare training throughput and device memory usage. | [Intermediate SFT Training Optimization](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/sft_training_pipeline), [Intermediate RL Training Backend Labs](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/rl_training_pipeline) |
| **Large language model inference and optimization** | Run and profile inference with Qwen3-1.7B and Qwen3-8B. Apply RMSNorm fusion and model quantization. For Qwen3-8B, also compare the effects of graph execution modes and weight prefetching. | [Qwen3 Inference Tutorial Series](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/llm_inference) |
| **Model conversion and offline inference** | Export YOLOv13 to ONNX, compile it into an OM model with ATC, and run inference using the ACL C++ API. Postprocess and visualize the results, then tune performance across multiple streams. | [Offline Inference with YOLOv13](https://gitcode.com/cann/cann-learning-hub/tree/master/reference_practice/yolov13_offline_inference) |
| **Multimodal and generative model inference** | Use LongCat-Next to generate text, speech, and images and to interpret images. Run a baseline with Sana-Video, profile inference, and verify the performance gains from fusion. | [Single-Card Inference with LongCat-Next](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/llm_inference/longcat_next), [Optimizing Sana-Video Inference](https://gitcode.com/cann/cann-learning-hub/tree/master/reference_practice/model_inference_optimization/sana_video) |

**Scenario 3: AI Application Development**

When creating an NPU instance, select the `cann_9.1.0_py3.12_A3_for_ai_open_${version}` template. Use the CANNLab cloud environment to build applications for retrieval-augmented generation (RAG), speech and multimodal interaction, embodied AI, and robotics.

| Application Area | Hands-on Tasks | Tutorials and Examples |
|:---|:---|:---|
| **Knowledge base question answering with RAG** | Split Markdown and TXT documents into chunks, generate embeddings, and build a vector index. Use a local language model to generate answers with source citations. Test when the model answers and when it declines to answer. | [Building a Local RAG Knowledge Base](https://gitcode.com/cann/cann-learning-hub/blob/master/reference_practice/ai_application_development/rag_knowledge_base.ipynb) |
| **Computer vision** | Classify images, detect objects with YOLO, and track multiple objects. Convert models, run inference, visualize results, and tune performance. | [Offline Inference with YOLOv13](https://gitcode.com/cann/cann-learning-hub/tree/master/reference_practice/yolov13_offline_inference), [Developing Intelligent Vision Systems](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ai_computing_embedded_system/06_vision_dev) |
| **Speech and multimodal interaction** | Combine speech recognition, speech synthesis, voice cloning, OCR, and large language models to build interactive voice and vision applications. Explore image understanding and generation. | [Edge–Cloud Collaboration and Multimodal Labs](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ascend_multimodal_practice), [Multimodal Inference with LongCat-Next](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/llm_inference/longcat_next) |
| **Agent interaction** | Build a Wordle agent that interacts with its environment over multiple turns. Use feedback from the environment, design a reward function, train the agent with reinforcement learning, and evaluate how well it solves the task. | [Hands-on Reinforcement Learning with Wordle](https://gitcode.com/cann/cann-learning-hub/tree/master/tutorials/rl_training_pipeline) |
| **Recommendation and retrieval** | Predict click-through rates, model user interests, and implement two-tower candidate retrieval and vector search. Train and export a recommendation model, then verify inference results. | [Building Recommender Systems with Torch-RecHub](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/torch-rechub) |
| **Domain-specific applications** | Fine-tune models on domain-specific data for medical question answering and math problem solving. Prepare data, train models, run inference, and evaluate results. | [Fine-Tuning Qwen3 for Medical Tasks](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/qwen3_medical_sft), [Fine-Tuning a Model for Math Problem Solving](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/swanlab_examples/math_solver_qwen2.5_lora) |
| **Embodied AI and robotics** | Train robotic arm control policies in the cloud and validate them offline. Use reinforcement learning for obstacle avoidance, simulate robots, and deploy models on edge hardware. | [Robotic Arm Training with VLA and LeRobot](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ascend_multimodal_practice/04_vla_lerobot), [Developing Intelligent Robotic Systems](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ai_computing_embedded_system/08_robot_dev) |
| **AI security** | Detect ransomware and malicious encrypted traffic, detect and defend against model backdoors, and generate and detect manipulated facial images. | [Hands-on AI Security Projects](https://gitcode.com/cann/cann-learning-hub/tree/master/contrib/tutorials/ai_security_nuist) |

## 1.4 Basic Concepts

| Term | Description |
|:---|:---|
| **Environment** | Cloud computing unit provided by CANNLab, including CANN software stack and development tools |
| **Image** | Pre-installed development environment template, including the CANN base package, Python environment, and other built-in tools |
| **Card-Hours** | Unit of measurement for NPU compute resources. NPU usage (card-hours) = number of NPU cards × runtime (hours). |
| **Core-Hours** | Unit of measurement for CPU compute resources. CPU usage (core-hours) = number of vCPUs × runtime (hours). |
| **Workspace** | Persistent storage directories mounted at `/mnt/workspace` and `/home` that retain data after the environment shuts down |
| **NPU Environment** | A computing environment equipped with A2 or A3 Ascend NPU cards |
| **950 simulation (CPU)** | In this ARM CPU environment, you can verify operator logic and run unit tests without physical NPU hardware. Select CPU when creating the environment. |
