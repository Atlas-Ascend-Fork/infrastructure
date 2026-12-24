## 3.1 Request an Environment

### 3.1.1 Resource Specifications

| Resource Type | Chip Model | Specification Options | Duration | Description |
|:---|:---|:---|:---|:---|
| **NPU (A2)** | Ascend A2 | 1-card: 16vCPUs/32GiB | 100 card-hours | General NPU computing |
| | | 1-card: 32vCPUs/32GiB | | |
| | | 8-card: 192vCPUs/1536GiB | | |
| **NPU (A3)** | Ascend A3 | 1-card: 40vCPUs/240GiB | 100 card-hours | High-end NPU computing |
| | | 8-card: 320vCPUs/1920GiB | | |
| **CPU (ARM)** | Kunpeng | 16vCPUs/32GiB | 720 core-hours | ARM only, x86 not supported |
| | | 32vCPUs/64GiB | | |

### 3.1.2 Usage Rules

**NPU environments:**

- You have a total of 100 card-hours. When you run out of card-hours, the environment **shuts down automatically** and releases its compute resources.
- NPU usage is measured in card-hours. For example, a quota of 100 card-hours allows an 8-card environment to run for up to 12.5 hours.
- If you run low on card-hours, you can earn points by completing CANN community tasks and redeem 100 points for 1 card-hour.
- **Running environments consume compute quota. We recommend stopping or deleting environments when you are not using them.**

**CPU environments:**

- You have a total of 720 core-hours. When you run out of core-hours, the environment **shuts down automatically** and releases its compute resources.
- CPU usage is measured in core-hours. For example, an environment with 16 vCPUs can run for up to 45 hours on a quota of 720 core-hours.
- **Running environments consume compute quota. We recommend stopping or deleting environments when you are not using them.**

> **Data retention after quota exhaustion:** When an environment shuts down automatically because it runs out of card-hours or core-hours, data in `/mnt/workspace` and `/home` is retained. Data in non-persistent directories is deleted.
>
> **Note:** Neither CPU nor NPU environments in CANNLab support Docker in Docker (DinD). You cannot start a Docker daemon inside the environment to run other containers. Write, compile, and debug your code directly in CANNLab.

### 3.1.3 Resource Application Limits

- You can apply for **one NPU resource and one CPU resource**.
- To switch between A2 and A3 NPU resource types, stop and delete the current environment, then create a new one.
- **Note: Deleting an environment also deletes the data in `/mnt/workspace` and `/home`.**

### 3.1.4 Automatic Shutdown of Idle Environments

**Idle time:** A period during which the platform determines that an environment is not in active use based on multiple activity and workload indicators. These include, but are not limited to, user operations in VS Code or WebIDE, active CPU workloads, tasks running on the NPU, and activities such as code compilation and file downloads. The platform assesses these indicators together rather than relying on a single metric.

To reduce idle resource usage, the platform automatically shuts down environments and releases their computing resources when the following continuous idle-time limits are exceeded:

- **Single-card NPU environments:** More than **30 minutes** of continuous idle time.
- **CPU environments:** More than **3 days (72 hours)** of continuous idle time.

- **Data retention:** After automatic shutdown, saved data under `/mnt/workspace` and `/home` is persisted; data in other directories is lost.
- **Resume use:** On the **Your Environments** page in CANNLab, find your environment and click **Start**. Reconnect once it starts.

> **Note:** Automatic shutdown interrupts running processes in the environment. Save your files promptly and store important data in persistent directories.

## 3.2 Environment Lifecycle Management

A CANNLab environment can be in any of the following states:

| State | Description | Consumes Card-Hours |
|:---|:---|:---|
| **Running** | The environment is running and ready for development. | Yes |
| **Stopped** | The environment is stopped. Data in `/mnt/workspace` and `/home` is retained. | No |
| **Sleeping** | Auto-suspended after prolonged inactivity, data retained | No |
| **Abnormal** | The environment has a problem or all compute resources are in use. Try stopping the environment and starting it again later. | No |
| **Deleted** | The environment has been deleted. Its data cannot be recovered. | - |

**Operations:**

- **Stop**: When you stop an environment manually or it shuts down automatically after its quota runs out, the platform releases its compute resources. Data in `/mnt/workspace` and `/home` is retained. Data in non-persistent directories is deleted.
- **Start**: Start a stopped or sleeping environment.
- **Delete**: Permanently delete the environment. **All data is unrecoverable after deletion.** Back up your data or push your code to a Git repository first.

## 3.3 Data Management

### 3.3.1 Persistent Storage

| Directory | Persistent | Description |
|:---|:---|:---|
| `/mnt/workspace` | ✅ Yes | Data is retained when the environment shuts down and cleared when you **delete** it. |
| `/home` | ✅ Yes | Data is retained when the environment shuts down and cleared when you **delete** it. |
| Other system directories | ❌ No | Data is lost when the environment is stopped or deleted. |

> **Important Notes**
>
> - Store important files such as code projects, datasets, and model files under `/mnt/workspace` or `/home`.
> - Deleting an environment is irreversible. Back up important data first.

### 3.3.2 File Upload and Download

File upload/download is supported directly via the WebIDE interface or VS Code plugin.

**Upload and download in WebIDE**

![Download and Upload commands in the WebIDE Explorer context menu](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/20_webide_upload_download_en.png)

> In WebIDE, the per-file limit is **50 MB** for uploads and **80 MB** for downloads. If a file exceeds the limit, split it into smaller parts or compress it before transfer, then reassemble or extract it at the destination.

**Download in VS Code**

![Download command in the VS Code Explorer context menu](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/21_vscode_download_en.png)

**Upload in VS Code:** Drag the file into the destination folder.

## 3.4 Code Project Management

### 3.4.1 Automatic Code Pull

When creating an environment, you can **add a preloaded code repository**. During environment instantiation, the repository will be **automatically cloned** to `/mnt/workspace`, with no manual pull required. If no preloaded code repository is added when creating the environment, no repository will be cloned during instantiation.

### 3.4.2 Git Password-Free Operations

The platform automatically configures SSH public/private keys based on AtomGit account binding, making `git clone` / `git push` password-free.

### 3.4.3 Switch Project Directory

- WebIDE: Select **File** > **Open Project**, then select the repository directory.
- VS Code: Select **File** > **Open Folder**, then select the repository directory.

### 3.4.4 Branch Management

When creating an environment, you can select one branch to clone automatically. To work on another branch later, switch to it manually.

## 3.5 Image Management

The image includes the CANN package, the Ascend C Toolkit operator development plugin, PyPTO Toolkit, and the CANNBot coding assistant.

### 3.5.1 View Current Image Version

**Method 1:** On the **Your Environments** page in CANNLab, hover over **Template/Spec** to view the details.

**Method 2:** Run the following command in the environment

```bash
cat /home/developer/image-version.txt
```

### 3.5.2 Image Version Update

| Scenario | Operation Method |
|:---|:---|
| Need a fresh environment | Back up your data, stop and delete the environment, then create a new one. |
| Upgrade CANN package only | Use the "CANN Package Upgrade" button |
| Upgrade operator plugin only | Search for the plugin name in "Extensions" and update |

> **Note:** Direct image upgrade is not currently supported.

### 3.5.3 Check and Upgrade the Preinstalled CANN Package

#### 3.5.3.1 Check CANN Version

The CANN package is pre-installed at `/home/developer/Ascend` (note: this differs from the default path for a manual installation `/usr/local/Ascend`).

**Method 1: Check environment variables**

```bash
env | grep ASCEND
```

**Method 2: View version file**

```bash
cat /home/developer/Ascend/ascend-toolkit/latest/opp/version.info
```

#### 3.5.3.2 Upgrade CANN Version

**Method 1: One-click upgrade from console (Recommended)**

1. On the **Your Environments** page in CANNLab, click **CANN Package Upgrade** for the environment you want to update.
2. Select the upgradable CANN package version (e.g., 9.0.0 official release, master branch build).
3. Verify the upgrade result:

```bash
cd /home/developer/.cann
./manage_cann_pkg.sh --version
```

A result of `task.status = 1` and `process = 100%` indicates a successful upgrade.

**Method 2: Manual installation**

After connecting via WebIDE or VS Code, manually download and install in the terminal.

### 3.5.4 Built-in Development Tools

#### 3.5.4.1 Ascend C Toolkit (Operator Development Plugin)

Pre-installed in the cloud development environment, providing:

| Feature | Description |
|:---|:---|
| **Project Creation** | One-click creation of pyasc operators and standard custom operators |
| **Compilation & Execution** | Visual compilation and execution, supports chip type configuration (A3/A5) |
| **Debugging** | Supports DumpTensor debugging, writing data to disk, and visualization |
| **Anomaly Detection** | Detects code anomalies, supports error location and navigation |
| **Performance Tuning** | Performance swimlane analysis and result charting |
| **Accuracy Comparison** | DumpTensor data visualization for accuracy comparison |
| **Unit Testing** | Supports unit testing for standard custom operators. |

**Upgrade Method**

After connecting to the environment, search for "Ascend C Toolkit" in the left sidebar "Extensions". If an "Update" icon appears on the "Ascend C Toolkit" plugin, a new version has been released. Update the version on the plugin details page. To simplify future operations, it is recommended to enable "Auto Update" on the plugin details page so later plugin versions are upgraded silently.

#### 3.5.4.2 PyPTO Toolkit

Pre-installed in the cloud development environment, a high-performance programming framework for AI accelerators that simplifies the development of complex fused operators and model networks.

| Feature | Description |
|:---|:---|
| **Tile Programming Model** | Hardware-aware data block (Tile) programming paradigm, fully leveraging NPU parallel capabilities |
| **Multi-level IR Compilation** | Tensor Graph → Tile Graph → Block Graph → Execution Graph automatic compilation optimization |
| **Automatic Code Generation** | Compiles to generate PTO virtual instructions, then compiles to target platform executable code |
| **Layered Abstraction** | Tensor layer for algorithm developers, Tile layer for performance experts, Block layer for system developers |
| **Accuracy Verification** | Golden reference generation, accuracy comparison and localization, bisection-based comparison |
| **Performance Tuning** | Measured performance data analysis, bottleneck localization, iterative optimization |

**Use Cases**

- Complex fused operator development (e.g., FlashAttention, MLA)
- Large model operator-level implementation and optimization
- Operator development requiring extreme performance tuning

**Upgrade Method**

After connecting to the environment, search for "PyPTO Toolkit" in the left sidebar "Extensions". If an "Update" icon appears on the "PyPTO Toolkit" plugin, a new version has been released. Update the version on the plugin details page. To simplify future operations, it is recommended to enable "Auto Update" on the plugin details page so later plugin versions are upgraded silently.

#### 3.5.4.3 CANNBot Plugin

The CANNBot tool is built into the terminal, supporting natural language interactive coding assistance and providing free token usage. For details, see the [CANNBot User Guide](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNBot/CANNBot-User-Guide.md).

**Upgrade Method**

After connecting to the environment, search for "CANNBot Toolkit" in the left sidebar "Extensions". If an "Update" icon appears on the "CANNBot Toolkit" plugin, a new version has been released. Update the version on the plugin details page. To simplify future operations, it is recommended to enable "Auto Update" on the plugin details page so later plugin versions are upgraded silently.

## 3.6 Check and Upgrade Environment Drivers

### 3.6.1 Check Driver Version

The current driver versions are **25.5.0 (A2) and 25.5.5 (A3)**, located at `/usr/local/Ascend/driver`.

```bash
cat /usr/local/Ascend/driver/version.info | grep Version
```

### 3.6.2 Driver Version Upgrade

Users cannot currently upgrade their environment drivers themselves. The platform plans all driver upgrades centrally.

## 3.7 Using VS Code to Connect

You can connect to a CANNLab cloud development environment from your local VS Code installation. Install the **CANNLab Dev Space** and **Remote-SSH** extensions first.

### 3.7.1 Sign In to AtomGit

Sign in to your AtomGit account and authorize access before connecting to the environment.

### 3.7.2 Connect to the Environment

In the CANNLab Dev Space extension, select an environment and connect to it.

![Open in Current Window action for a running environment](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/08_vscode_connect_en.png)

### 3.7.3 Manually Close the SSH Connection

In VS Code, click the remote connection indicator in the lower-left corner and select **Close Remote Connection**.

![Remote connection indicator in the lower-left corner of VS Code](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/36_vscode_disconnect.png)

![Close Remote Connection command in VS Code](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/22_vscode_close_remote_en.png)

### 3.7.4 Sign Out of AtomGit

In the CANNLab Dev Space extension, select **Sign Out**.

![CANNLab Dev Space account entry in the VS Code status bar](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/37_vscode_logout1.png)

![Sign Out button on the AtomGit Sign In tab](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/38_vscode_logout2_en.png)

### 3.7.5 Reset the Cloud Environment's SSH Credentials

In the CANNLab Dev Space extension in VS Code, open the menu for the environment and select **Reset SSH Credentials**.

![Reset SSH Credentials command in the CANNLab Dev Space environment menu](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/39_vscode_reset_ssh_en.png)
