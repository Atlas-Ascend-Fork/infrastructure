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

Based on the pre-installed CANN environment and Ascend C Toolkit plugin, complete Ascend C custom operator development, compilation, debugging, and performance tuning in the cloud. Supports creation, compilation, anomaly detection, and performance analysis of standard custom operators and pyasc operators.

**Scenario 2: Model Training and Inference**

Use A2/A3 NPU compute for supervised fine-tuning (SFT), inference deployment, and evaluation of lightweight large models. Both 1-card and 8-card configurations are supported.

**Scenario 3: AI Application Development (Planned)**

Build AI application scenarios such as RAG retrieval-augmented generation, AI Agent orchestration, and multimodal applications based on the CANNLab cloud environment.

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
