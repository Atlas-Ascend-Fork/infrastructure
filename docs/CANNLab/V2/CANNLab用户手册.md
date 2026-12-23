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
        - [3.5.4.3 CANNBot 插件](#3543-cannbot-插件)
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
    - [4.7 会话与项目管理](#47-会话与项目管理)
    - [4.8 约束与限制](#48-约束与限制)
    - [4.9 常见问题](#49-常见问题)
      - [Q1：提示“环境连接失败”，工作台服务无响应](#q1提示环境连接失败工作台服务无响应)
  - [5. 常见问题](#5-常见问题)
    - [5.1 创建环境类问题](#51-创建环境类问题)
      - [Q1：创建环境时提示资源不足](#q1创建环境时提示资源不足)
    - [5.2 WebIDE 连接类问题](#52-webide-连接类问题)
      - [Q1：页面隔一段时间，提示："网络不稳定，webide恢复中，请稍后（28秒）"](#q1页面隔一段时间提示网络不稳定webide恢复中请稍后28秒)
      - [Q2：使用过程中，页面突然提示："WebIDE环境准备中，大约需要1-2分钟，请您耐心等待"](#q2使用过程中页面突然提示webide环境准备中大约需要1-2分钟请您耐心等待)
      - [Q3：页面弹窗报"连接错误"，报错："云开发环境网络连接不稳定，您可以再次尝试连接（或者重启）以恢复连接。"](#q3页面弹窗报连接错误报错云开发环境网络连接不稳定您可以再次尝试连接或者重启以恢复连接)
    - [5.3 VS Code 连接类问题](#53-vs-code-连接类问题)
      - [Q1：VS Code 隔一段时间不操作会断连，且需要再次进行 AtomGit 授权](#q1vs-code-隔一段时间不操作会断连且需要再次进行-atomgit-授权)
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
| **多种算力规格** | 支持 A2、A3 昇腾算力环境以及 950 CPU 仿真环境 |
| **双端连接** | 支持 WebIDE（浏览器直接使用）与本地 VS Code Remote-SSH 远程连接 |
| **数据持久化** | 持久化目录 `/mnt/workspace` 和 `/home` 在环境关机后数据保留，保障代码安全 |
| **免费算力** | 开发者可获得 100 卡时的初始免费额度，之后可用积分兑换更多卡时。 |
| **工具链集成** | 内置 Ascend C Toolkit 算子开发插件，PyPTO Toolkit、CANNBot Toolkit 等辅助工具 |

### 1.3 应用场景

**场景一：昇腾算子开发**

基于预置的 CANN 环境和 Ascend C Toolkit 插件，在云端完成 Ascend C 自定义算子的开发、编译、调试与性能调优。支持标准自定义算子和 pyasc 算子的新建、编译、异常检测与性能分析。

**场景二：模型训练与推理**

利用 A2/A3 NPU 算力，对轻量级大模型进行监督微调（SFT）、推理部署和模型评估。支持 1 卡和 8 卡两种规格。

**场景三：AI 应用开发（规划中）**

基于 CANNLab 云端环境，构建 RAG 检索增强生成、AI Agent 智能体编排、多模态应用等 AI 应用场景。

### 1.4 基本概念

| 术语 | 说明 |
|:---|:---|
| **环境** | CANNLab 提供的云端计算单元，包含 CANN 软件栈及开发工具 |
| **镜像（Image）** | 预装好开发环境的模板，包含 CANN 基础包、Python 环境及其他内置工具 |
| **卡时（Card-Hours）** | NPU 算力资源的计量单位。NPU 用量（卡时）= NPU 卡数 × 运行时长（小时）。 |
| **核时（Core-Hours）** | CPU 算力资源的计量单位。CPU 用量（核时）= vCPU 数量 × 运行时长（小时）。 |
| **工作空间** | 挂载在 `/mnt/workspace` 和 `/home` 的持久化存储目录，环境关机后数据保留 |
| **NPU 环境** | 搭载昇腾 NPU 卡的计算环境，支持 A2 和 A3 |
| **CPU 仿真环境** | 搭载 ARM CPU 的计算环境，用于在不依赖 NPU 的情况下验证算子逻辑和运行单元测试。 |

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

3. 在左侧导航栏选择 **我的环境**，然后点击 **新建环境** 创建 NPU 环境

   ![CANNLab 入口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/02_cannlab_create_v2.png)

   根据需要选择 A2 或者 A3 环境，选择模板和 NPU 规格。

   ![CANNLab 入口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/03_cannlab_createnpuenv_v2.png)

   NPU 环境创建后会自动启动。您可以在 **我的环境** 页面执行开机、关机、连接、升级 CANN 包和删除操作。

   ![CANNLab 入口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/04_cannlab_trnon_connectenv_v2.png)

4. 您也可以按相同的步骤创建 CPU 环境。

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
> - 如遇到页面卡住或连接断开，可尝试关机再开机恢复环境

##### 2.2.2.2 本地 VS Code 连接

1. 点击 **连接**，然后选择 **Visual Studio Code（本地）**
2. 首次使用需安装 CANNLab Dev Space 和 Remote - SSH 插件，根据提示安装即可
3. 点击插件图标 -> "登录"，在浏览器中选择 AtomGit 账号授权

   ![VS Code 插件登录界面](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/07_vscode_login.png)

4. 登录后，在环境列表中找到要连接的运行中环境，点击该环境右侧的插头图标（悬浮提示为「在当前窗口中连接...」），即可在当前 VS Code 窗口中连接该环境

   ![VS Code 远程连接](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/08_vscode_connect.png)

5. 点击插件图标 -> "安装" -> 选择 **"Linux"** -> "信任文件夹并继续"

6. 连接成功后，即可看到如下窗口：

   ![VS Code 连接成功窗口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/09_vscode_connected_v2.png)

### 2.3 验证结果

连接成功后（无论使用 WebIDE 还是 VS Code），可在终端中执行以下命令验证环境：

```bash
# 查看 NPU 信息
npu-smi info

# 查看 CANN 版本
env | grep ASCEND

# 查看镜像版本
cat /home/developer/image-version.txt
```

## 3. 用户指南

### 3.1 环境申请

#### 3.1.1 环境提供的算力规格

| 资源类型 | 芯片型号 | 规格选项 | 使用时长 | 说明 |
|:---|:---|:---|:---|:---|
| **NPU (A2)** | 昇腾 A2 | 1卡：16vCPUs/32GiB | 100卡时 | 通用 NPU 算力 |
| | | 1卡：32vCPUs/32GiB | | |
| | | 8卡：192vCPUs/1536GiB | | |
| **NPU (A3)** | 昇腾 A3 | 1卡：40vCPUs/240GiB | 100卡时 | 高配 NPU 算力 |
| | | 8卡：320vCPUs/1920GiB | | |
| **CPU (ARM)** | 鲲鹏 | 16vCPUs/32GiB | 720核时 | 仅支持 ARM，不支持 x86 |
| | | 32vCPUs/64GiB | | |

#### 3.1.2 使用规则

**NPU 环境：**

- 总计 100 卡时，消耗完将**自动关机**并释放资源
- 算力消耗以卡时为单位。例如，100 卡时的额度可供 8 卡环境运行最多 12.5 小时。
- 卡时不足时，可参与 CANN 社区任务赚积分兑换算力（100 积分 = 1 卡时）
- **环境开机即消耗算力，建议不用时及时关机或删除**

**CPU 环境：**

- 总计 720 核时，消耗完将**自动关机**并释放资源
- 算力消耗以"核时"为单位，如创建 16vCPUs 环境，最多可用 45 小时
- **环境开机即消耗算力，建议不用时及时关机或删除**

> **额度耗尽后的数据保留：** 卡时或核时耗尽触发自动关机后，`/mnt/workspace` 和 `/home` 中的数据会保留，非持久化目录中的数据会被清除。
>
> **注意：** CANNLab 的 CPU 和 NPU 环境均不支持 Docker in Docker（DinD），即不支持在环境内启动 Docker 服务并运行其他容器。请直接在 CANNLab 环境中编写、编译和调试代码。

#### 3.1.3 环境申请限制

- NPU 和 CPU 资源**可各申请一个**
- NPU 资源类型（A2/A3）不支持直接切换，需关机、删除后重新创建
- **注意：环境删除时，`/mnt/workspace` 和 `/home` 数据不会保存**

#### 3.1.4 闲时环境自动关机

**闲时定义：** 闲时是指平台根据多维度统计，判定环境未处于有效使用状态的时段。判定维度包括但不限于 在 VS Code 或 WebIDE 中的操作、CPU 有效负载、NPU 任务运行情况，以及代码编译、文件下载等活动。平台综合上述信息进行判断，而非仅依据单一指标。

为减少闲置算力占用，平台在环境持续空闲超过以下时长后，将自动关机并释放算力资源：

- **单卡 NPU 环境：** 持续空闲超过 **30 分钟**。
- **CPU 环境：** 持续空闲超过 **3 天（72 小时）**。

- **数据保留：** 自动关机后，`/mnt/workspace` 和 `/home` 目录下已保存的数据持久化保留，其他目录数据丢失。
- **再次使用：** 在 CANNLab 环境列表中找到对应环境，点击 **“开机”**，待环境启动后重新连接使用。

> **注意：** 自动关机会中断环境中正在运行的进程，请及时保存文件，并将重要数据存放在持久化目录中。

### 3.2 环境管理

CANNLab 环境存在以下状态：

| 状态 | 说明 | 是否消耗卡时 |
|:---|:---|:---|
| **运行中** | 环境正在运行，可进行开发操作 | 是 |
| **关机** | 环境已停止，`/mnt/workspace` 和 `/home` 数据保留 | 否 |
| **休眠** | 长时间无操作自动挂起，数据保留 | 否 |
| **异常** | 环境本身存在异常，或者算力资源已分配完。建议稍后关机再开机重试 | 否 |
| **已删除** | 环境已销毁，数据不可恢复 | - |

**操作说明：**

- **关机**：手动关机和额度耗尽触发的自动关机均会释放算力资源。`/mnt/workspace` 和 `/home` 中的数据会保留，非持久化目录中的数据会被清除。
- **开机**：重新启动已关机或休眠的环境。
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

平台基于 AtomGit 账号绑定自动完成 SSH 公私钥配置，`git clone` / `git push` 全程免密。

#### 3.4.3 切换工程目录

- WebIDE：文件（File）-> 打开项目（Open Project）-> 选择对应仓库目录
- VS Code：文件（File）-> 打开文件夹（Open Folder）-> 选择对应仓库目录


#### 3.4.4 分支管理

当前自动 clone 代码时支持选择一个分支，如后续需其他分支请手动切换。

### 3.5 镜像管理

CANNLab 环境基于预配置的镜像创建，镜像中内置了 CANN 软件包、Ascend C Toolkit 算子开发插件、PyPTO Toolkit、CANNBot 编码辅助等开发工具。本节介绍如何查看和更新镜像中的组件。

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
| 需要全新环境 | 关机 -> 删除环境 -> 重新创建（注意备份数据） |
| 仅升级 CANN 包 | 使用"CANN包升级"按钮 |
| 仅升级算子插件 | 在"扩展"中搜索插件名称更新 |

> **注意：** 暂不支持直接升级镜像。

#### 3.5.3 内置CANN软件包查看与升级

CANN 软件包是昇腾 AI 处理器的核心软件栈，已预装在环境中。

##### 3.5.3.1 查询 CANN 版本

CANN 包安装路径为 `/home/developer/Ascend`（注意：区别于自行安装的默认路径 `/usr/local/Ascend`）。

**方式一：查询环境变量**

```bash
env | grep ASCEND
```

**方式二：查看版本文件**

```bash
cat /home/developer/Ascend/ascend-toolkit/latest/opp/version.info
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

通过 WebIDE 或 VS Code 连接后，在终端中可手动下载安装。

除了 CANN 软件包，镜像中还预装了多种开发辅助工具，用于提升算子开发、性能调优等场景的效率。

#### 3.5.4 内置开发工具

环境中预装了多种开发辅助工具，提升开发效率。

##### 3.5.4.1 Ascend C Toolkit（算子开发插件）

预装于云开发环境中，提供：

| 功能 | 说明 |
|:---|:---|
| **工程创建** | 支持 pyasc 算子和标准自定义算子一键新建 |
| **编译与执行** | 可视化编译运行，支持芯片类型配置（A3/A5） |
| **调试** | 支持 DumpTensor 调试，数据落盘与可视化 |
| **异常检测** | 检测代码异常，支持错误定位与跳转 |
| **性能调优** | 性能泳道分析与结果拼图 |
| **精度对比** | DumpTensor 数据可视化精度对比 |
| **单元测试** | 支持对标准自定义算子运行单元测试。 |

**升级方式**

连接到环境后，左侧栏"扩展"中搜索 "Ascend C Toolkit"，在搜索到的 "Ascend C Toolkit" 插件上如果有"更新"图标，说明发布了新版本，在插件详情页面更新版本。为了简化操作，建议在插件详情页面勾选"自动更新"选项，后续插件将静默升级。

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

连接到环境后，左侧栏"扩展"中搜索 "PyPTO Toolkit"，在搜索到的 "PyPTO Toolkit" 插件上如果有"更新"图标，说明发布了新版本，在插件详情页面更新版本。为了简化操作，建议在插件详情页面勾选"自动更新"选项，后续插件将静默升级。

##### 3.5.4.3 CANNBot 插件

终端内置 CANNBot 工具，支持自然语言交互式编码辅助，提供免费token使用，具体可参考 [CANNBot用户手册](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNBot/CANNBot-User-Guide.md) 。

**升级方式**

连接到环境后，左侧栏"扩展"中搜索 "CANNBot Toolkit"，在搜索到的 "CANNBot Toolkit" 插件上如果有"更新"图标，说明发布了新版本，在插件详情页面更新版本。为了简化操作，建议在插件详情页面勾选"自动更新"选项，后续插件将静默升级。


### 3.6 环境驱动版本查看与升级

#### 3.6.1 查询驱动版本

当前驱动版本为 **25.5.0（A2）、25.5.5（A3）**，路径为 `/usr/local/Ascend/driver`。

```bash
cat /usr/local/Ascend/driver/version.info | grep Version
```

#### 3.6.2 驱动版本升级

暂不支持个人对环境的驱动版本升级，由平台统一规划。


### 3.7 VS Code 连接基本使用

CANNLab 支持通过本地 VS Code 远程连接云开发环境，需要安装 **CANNLab Dev Space** 和 **Remote-SSH** 插件。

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

在 CANNLab Dev Space 插件中选择退出登录。

![退出登录1](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/37_vscode_logout1.png)

![退出登录2](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/38_vscode_logout2.png)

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

进入会话后，界面分为左侧、中间、右侧和底部四个区域。

![AI 工作台会话界面：左侧项目与会话、中间对话、右侧文件区、底部输入框](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/47_ai_workbench_interface.png)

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
| GitCode 账号 | 已登录 |
| 白名单 | GitCode 用户名已开通 |
| CANNLab 环境 | 已创建并处于**运行中** |
| 工作台服务 | 已在环境终端中安装并启动 |

**操作步骤**

1. 登录 GitCode 账号，并确认 GitCode 用户名已开通白名单。
2. 进入 CANNLab **我的环境**，创建环境并等待状态变为**运行中**。

   完成后，**我的环境**列表中该环境显示为**运行中**。

   ![CANNLab 我的环境与左侧导航中的 AI 工作台入口](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/41_ai_workbench_env_running.png)

3. 连接该环境并打开终端，执行以下命令安装并启动 AI 工作台服务：

   ```bash
   npm install -g cannbot-core && cannbot-core serve
   ```

4. 完成后，终端提示服务已在后台启动。

   ![终端中启动 AI 工作台服务](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/42_ai_workbench_start_service.png)

5. 在 CANNLab 左侧导航点击 **AI 工作台**。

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

5. 在输入框中用自然语言描述任务，然后点击输入框右下角的发送按钮。

   完成后，页面会进入会话，Agent 开始执行任务。

   ![输入任务并发送](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/45_ai_workbench_first_task.png)

6. 在对话中查看执行过程和结果；右侧切换到 **变更** 可以查看文件改动。

   ![查看执行结果和文件变更](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/46_ai_workbench_task_result.png)

> **说明：** 在首页输入框输入任务会直接开始新会话；在会话中点击左侧 **新会话** 可回到首页输入框。

### 4.4 与 Agent 对话

**选择 Agent**

在输入框上方选择一个 Agent。选中的 Agent 会高亮显示，本节以 **Claude Code** 为例。

**发送任务**

1. 在输入框中用自然语言描述任务。
2. 点击输入框右下角的发送按钮。

完成后，页面进入会话，Agent 开始执行任务。

![选择 Claude Code 并输入任务](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/45_ai_workbench_first_task.png)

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
   - **代码仓导入**：填写 GitCode 仓库地址，点击 **读取仓库**，按提示完成文件预览和基本信息。

   ![本地上传技能包](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/55_ai_workbench_skill_upload_local.png)

   ![从 GitCode 代码仓导入技能](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/56_ai_workbench_skill_upload_repo.png)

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
3. 右侧会显示文件内容；点击右上角的放大图标可以放大查看，点击 **文件列表** 返回文件树。

在 **按文件名搜索** 中输入文件名，可以快速定位文件。如果文件列表没有及时更新，点击右上角的 **刷新**。

![右侧文件树](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/58_ai_workbench_file_tree.png)

![文件内容预览](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/59_ai_workbench_file_preview.png)

**预览 HTML 和图片**

**预览** 页签仅对 HTML 和图片类型文件开放。在 **文件** 页签中查看这类文件时，会显示预览按钮；点击后跳转到 **预览** 页签。

**查看变更**

1. 点击右侧的 **变更** 页签。
2. **变更** 页签会先列出当前 Git 工作区中的变更文件；选择一个文件。
3. 右侧会显示该文件的行级对比：绿色为新增，红色为删除，顶部显示新增和删除行数；点击右上角的放大图标可以放大查看。

点击顶部的 **变更列表**，可以返回变更文件列表。

![变更对比](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/60_ai_workbench_file_diff.png)

### 4.7 会话与项目管理

**管理会话**

在左侧会话列表中，点击会话右侧的 **...**，打开操作菜单。

| 操作 | 说明 |
|:---|:---|
| **置顶** | 将会话移到左侧 **置顶** 分组；置顶后，菜单中的 **置顶** 会变为 **取消置顶** |
| **重命名** | 修改会话名称 |
| **标记为未读** | 将会话标记为未读 |
| **归档** | 归档会话；归档后不在当前会话列表中显示 |
| **删除** | 删除会话 |

![会话操作菜单](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/61_ai_workbench_session_menu.png)

置顶后，会话会显示在左侧的 **置顶** 分组中。

![置顶后的会话和取消置顶菜单](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/63_ai_workbench_session_state.png)

**查看已归档对话**

归档后的会话不会显示在当前会话列表中。在左侧导航底部点击 **设置**，进入 **已归档对话**，可以查看归档的会话。

![已归档对话列表](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/64_ai_workbench_archived_sessions.png)

在已归档对话列表中，可以把会话 **恢复** 或 **删除**。

**项目信息**

在左侧项目列表中，点击项目名称右侧的 **...**，可以查看项目名称、会话数量和目录路径。

点击项目右侧的箭头，可以展开或收起该项目下的会话。

![项目信息](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/62_ai_workbench_project_menu.png)

### 4.8 约束与限制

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
| 浏览器预览 | 文本/代码 2 MB；图片 8 MB；其他二进制 4 MB | 超出时不预览 |
| 磁盘剩余空间 | 低于 10 GB | 拒绝新的上传、技能安装或大文件写入 |
| 空闲会话回收 | 5 分钟 | 子代理完成后立即回收 |
| 白名单 | 按 GitCode 用户名开通 | 暂未提供外部自助申请通道 |

同一环境下的多个页签共享上述并发配额。

> **说明**
> 上传、技能和日志的配额包含在数据目录总配额内，不是额外叠加；以上为当前版本的默认限制，后续可能调整。

### 4.9 常见问题

#### Q1：提示“环境连接失败”，工作台服务无响应

**【问题现象】**
打开 AI 工作台或提交任务时，页面提示 **环境连接失败**，并显示“cannbot-core无响应，请在环境终端运行：”。

![环境连接失败提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/65_ai_workbench_connection_failed.png)

**【问题原因】**
CANNLab 环境中没有安装或启动 AI 工作台服务。

**【解决思路】**

1. 进入该环境的终端。
2. 执行以下命令，安装并启动 AI 工作台服务：

   ```bash
   npm install -g cannbot-core && cannbot-core serve
   ```

3. 回到 AI 工作台，重新选择该环境。

## 5. 常见问题

### 5.1 创建环境类问题

#### Q1：创建环境时提示资源不足

**【解决思路】** 当前资源池已无可用资源，请更换算力规格重试。

### 5.2 WebIDE 连接类问题

#### Q1：页面隔一段时间，提示："网络不稳定，webide恢复中，请稍后（28秒）"

进入WebIDE时隔几秒钟就会出现以下错误：

![网络不稳定提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/10_webide_network_unstable.png)

**【问题原因】**
网络不稳定，导致 WebIDE 客户端与服务端的连接断开。

**【解决思路】** 请按以下步骤检查网络连接。

- 如果使用了代理或 VPN，**请暂时关闭后重试**，确认连接是否恢复。
- 尝试更换网络环境（如从 Wi-Fi 切换到有线网络，或切换到手机热点测试）
- 如果以上方法均无法解决，请通过[问题反馈](#61-问题反馈)提交当前页面的 URL 和报错截图。

#### Q2：使用过程中，页面突然提示："WebIDE环境准备中，大约需要1-2分钟，请您耐心等待"

![WebIDE环境准备中](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/11_webide_preparing.png)

**【问题原因】**
执行高负载任务导致 CPU 或内存被打满，codearts-server 进程被 kill，WebIDE 无法正常连接。

**【问题排查】**

- 请使用浏览器 F12 打开，点击 "Network" 页签，F5 刷新页面，确认：shim 接口是否为 pending 状态，无法调用。

![shim接口pending状态](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/12_webide_network_pending.png)

- 尝试使用 VS Code 进行连接，若连接成功，说明是 codearts-server 进程被 kill，可通过以下方式恢复。
- 如果 VS Code 也无法连接，请通过[问题反馈](#61-问题反馈)提交当前页面的 URL 和报错截图，以便排查服务端问题。

**【恢复手段】**

- 方法一：通过 VS Code 的 SSH 终端手动拉起该进程

  ```bash
  ~/codearts/bin/codearts-server --without-connection-token --locale zh-cn --port 8888 --host 127.0.0.1 >~/code-server.log 2>&1 &
  ```

  确认进程启动成功：

  ```bash
  ps -ef | grep codearts-server
  ```

  确认进程启动成功后，刷新页面即可恢复。
- 方法二：环境关机、再开机后可自动拉起该进程


#### Q3：页面弹窗报"连接错误"，报错："云开发环境网络连接不稳定，您可以再次尝试连接（或者重启）以恢复连接。"

![网络连接不稳定](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/14_webide_conn_error.png)

**【解决思路】**

1. 检查网络访问环境，确认满足平台的网络访问要求
2. 点击"重新连接"，尝试恢复连接
3. 可能是 AtomGit 缓存失效或被清理，可尝试退出 AtomGit 账号并重新登录，然后重新进入 CANNLab 平台。
4. 如果仍无法恢复连接，请通过[问题反馈](#61-问题反馈)报告此故障。

![WebIDE 连接被抢占提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/13_webide_preempted.png)

### 5.3 VS Code 连接类问题

#### Q1：VS Code 隔一段时间不操作会断连，且需要再次进行 AtomGit 授权

**【问题现象】**
VS Code 断连后重新连接时需要跳转 AtomGit 进行登录授权。

**【问题原因】**
VS Code 通过 remote-ssh 连接服务器，网络断开会导致需要重新连接。开发者插件有闲时自动退出登录功能，当前闲时时间为 24 小时，只要 24 小时内有操作，原则上不会断开。

**【解决思路】**

- 如果 VS Code 频繁断连，排查是否存在网络抖动，如电脑休眠、代理网络不稳定等
- 如果断连后重新连接还需跳转 AtomGit 登录，确认插件是否为最新版本，旧版本闲时时间为 2 小时

#### Q2: VS Code 无法连接排查思路

**【问题现象】** VS Code 无法连接到 CANNLab 环境

![WebSocket 连接失败提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/15_vscode_websocket_error.png)

![WebSocket 连接握手超时提示](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/16_vscode_websocket_error2.png)


**【解决思路】**

1. 确认是否为首次使用，首次使用需检查 CANNLab Dev Space 插件和 Remote-SSH 配置
2. 若非首次使用：
   - 尝试主动断开 SSH 并重新连接（参考 3.7.3）
   - 使用 WebIDE 连接，若 WebIDE 也无法连接，尝试环境关机再开机
   - 如果 WebIDE 可以连接，说明环境正常。请通过[问题反馈](#61-问题反馈)提交 VS Code 的连接错误日志。
3. 若以上方式均无效，尝试卸载 Remote-SSH 插件后重新连接

#### Q3: Could not establish connection（多台电脑同时连接）

**【问题现象】** 环境连接成功后，SSH 连接中断并反复重连。

![连接错误提示](https://raw.gitcode.com/user-images/assets/8739409/b04ac410-3a76-44b6-ba48-2383833f6894/image.png)

日志报错：`ssh: connect to host 127.0.0.1 port 20022: Connection refused`


![日志报错](https://raw.gitcode.com/user-images/assets/8739409/4a345337-2919-425d-916a-0284490ea76b/image.png)

**【问题原因】** VS Code 不支持多台电脑同时连接同一环境。

**【解决思路】** 关闭其中一台电脑的连接即可。

#### Q4: Could not establish connection（Bad permissions）

**【问题现象】**
日志报错：`Bad permissions. Try removing permissions for user: \Everyone (S-1-1-0) on file C:/Users/xxxxx/.ssh/config`

**【解决思路】**

1. 点击 VS Code 左下角齿轮设置按钮，进入设置
2. 搜索 `remote ssh`，添加 config 文件路径，如 `C:\Users\xxx\.atomgitdevenv\.ssh\config`

![设置路径](https://raw.gitcode.com/user-images/assets/8739409/2631ef06-469b-4b20-8559-c4f9ecdf17fd/image.png)


### 5.4 其它问题

#### Q1：编译算子时提示找不到头文件

**【解决思路】** 加载 CANN 环境变量

```bash
source /home/developer/Ascend/ascend-toolkit/set_env.sh
```

#### Q2：找不到代码工程目录

**排查**：执行 `ls /mnt/workspace` 查看代码目录是否存在。如果代码未自动拉取，请通过[问题反馈](#61-问题反馈)提交 Issue。

## 6. 问题反馈

### 6.1 问题反馈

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
| **镜像升级** | 暂不支持直接升级镜像，需关机、删除环境后重新创建 |
| **驱动升级** | 暂不支持个人环境的驱动版本升级，由平台统一规划 |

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
  - 镜像内新增闲时检测功能：CPU 3天无使用自动关机，NPU 30分钟无使用自动关机
  - 镜像内新增“CANN Resource Monitor”插件：针对环境容器CPU、内存、磁盘进行监控，超过阈值时弹窗提醒，防止资源过载导致环境异常
  - 镜像内优化WebIDE环境中CANNWork、Ascend C Toolkits等插件下载慢的问题，实现分钟级更新
  - 镜像内限制WebIDE环境单文件上传与下载的大小（下载最大支持80M、上传最大支持50M）

#### 2026年10月

- **[2026/10/20]** 1030版本发布，主要特性有：
  - 超级入口：内置[cann-judge](https://cannjudge.cn/home)入口，提供赛训一体功能，支持在本平台进行cann-judge算子开发题目练习
  - 单卡NPU环境：持续空闲超过30分钟时，自动关机

#### 2026年9月

- **[2026/09/30]** 930版本发布，主要特性有：
  - 超级入口：内置[cann-learning-hub](https://gitcode.com/cann/cann-learning-hub)，提供学训一体功能，支持在本平台运行教程

#### 2026年8月

- **[2026/08/31]** 830版本发布，主要特性有：
  - 新增分设镜像：一个CPU+一个NPU环境，数据互通共享，CPU开发，NPU验证
  - A5仿真（CPU）环境默认用户更改为 developer（830前为root用户）
  - 镜像能力增强：①新增内置triton-ascend和tilelang的whl包；②内置开发插件升级；③ Git免配置优化：~/.gitconfig内置user.name，user.email信息
- **[2026/08/03]** CANNLab新版本全面上线开放：
  - 一账到底：使用 GitCode 账号即可直接使用 CANNLab，无需单独登录华为云。
  - 全新体验优化：CANN首页增加"CANNLab"入口进入环境，上线"帮助文档"
  - VS Code 连接：升级至CANNLab Dev Space插件

#### 2026年7月

- **[2026/07/22]** NPU单卡和CPU镜像能力增强：①新增内置Jupyter功能，支持notebook运行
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
- **[2026/04/21]** 支持 A3 环境和 A5 仿真环境（CPU），内置算子开发插件 huawei-op-devtools-vscode-plugin 更新到 1.2.9 版本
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
- **[2026/02/09]** 正式版本上线，面向 CANN 社区全面放开，使用无需再添加白名单

#### 2026年1月

- **[2026/01/30]** 1月公测版本上线，具备数据持久化能力、限时总计 100 卡时、支持本地 VS Code（仅限蓝区便携使用），同时优化：
  - 登录验证时询问"是否开启双重验证"，可设置 30 天内免提醒
  - 支持 WebIDE 多窗口作业（支持最多 3 个）

#### 2025年12月

- **[2025/12/15]** 内测版本上线，GitCode 开放"云开发"入口，白名单开放内测
