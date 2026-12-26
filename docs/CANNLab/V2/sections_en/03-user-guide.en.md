## 3.1 Request an Environment

### 3.1.1 Resource Specifications

| Resource Type | Chip Model | Specification Options | Initial Compute Quota | Description |
|:---|:---|:---|:---|:---|
| **NPU (A2)** | Ascend A2 | 1-card: 16vCPUs/32GiB | 100 card-hours (shared with A3) | General NPU computing |
| | | 1-card: 32vCPUs/32GiB | | |
| | | 8-card: 192vCPUs/1536GiB | | No whitelist approval required |
| **NPU (A3)** | Ascend A3 | 1-card: 40vCPUs/240GiB | 100 card-hours (shared with A2) | High-end NPU computing |
| | | 8-card: 320vCPUs/1920GiB | | Whitelist required. [Request access](https://gitcode.com/cann/infrastructure/issues) (see Section 3.1.3) |
| **CPU (ARM)** | Kunpeng | 16vCPUs/32GiB | 720 core-hours | ARM only, x86 not supported |
| | | 32vCPUs/64GiB | | |

### 3.1.2 Usage Rules

**NPU environments:**

- A2 and A3 environments share an initial quota of 100 card-hours. When you run out of card-hours, the environment **shuts down automatically** and releases its compute resources.
- NPU usage is measured in card-hours. For example, a quota of 100 card-hours allows an 8-card environment to run for up to 12.5 hours.
- If you run low on card-hours, you can earn points by completing CANN community tasks and redeem 100 points for 1 card-hour.

**CPU environments:**

- You have a total of 720 core-hours. When you run out of core-hours, the environment **shuts down automatically** and releases its compute resources.
- CPU usage is measured in core-hours. For example, an environment with 16 vCPUs can run for up to 45 hours on a quota of 720 core-hours.

> **Stopping and deleting environments:** Running NPU environments consume card-hours, and running CPU environments consume core-hours. When you take a break, save your work and stop the environment. Deleting an environment permanently removes all its data. Delete it only after you have confirmed that you no longer need it and backed up important data.
>
> **Data retention after quota exhaustion:** When an environment shuts down automatically because it runs out of card-hours or core-hours, data in `/mnt/workspace` and `/home` is retained. Data in non-persistent directories is deleted.
>
> **Note:** Neither CPU nor NPU environments in CANNLab support Docker in Docker (DinD). You cannot start a Docker daemon inside the environment to run other containers. Write, compile, and debug your code directly in CANNLab.

### 3.1.3 Resource Application Limits

- You can apply for **one NPU resource and one CPU resource**.
- **8-card A2**: Select this specification on the **New Environment** page without whitelist approval.
- **8-card A3**: You must obtain whitelist approval before selecting this specification. Redeeming points for card-hours does not grant access to 8-card A3 environments.
- **Requests and support**: To request 8-card A3 access or report a missing or unavailable specification, open an issue in [cann/infrastructure](https://gitcode.com/cann/infrastructure/issues) using the **CANNLab资源规格与白名单申请** template. Include the chip model, available specifications, workload, and estimated card-hours.
- **Tasks and competitions**: For open-source task acceptance testing, register your request with your Huawei operations contact. For competitions, contact the event organizers first.
- You cannot switch directly between A2 and A3. Back up your data, stop and delete the current environment, then create an environment of the required type.
- **Note: Deleting an environment also deletes the data in `/mnt/workspace` and `/home`.**

### 3.1.4 Automatic Shutdown of Idle Environments

**How an instance detects inactivity**

When you use a CANNLab image that supports automatic shutdown when idle, each instance runs a dedicated process built into the image to detect inactivity. It considers several factors together, including user activity in VS Code and WebIDE, CPU load, running NPU tasks, code compilation, and file downloads.

**Automatic shutdown rules**

The following rules apply when the image supports automatic shutdown when idle.

| Environment type | Automatic shutdown rule |
|:---|:---|
| Single-card A2 or A3 NPU | Shuts down automatically after more than **30 minutes** of continuous inactivity. |
| 8-card A2 or A3 NPU | **No automatic shutdown when idle.** Stop the environment manually. |
| CPU | Shuts down automatically after more than **3 days (72 hours)** of continuous inactivity. |

> **Note:** Some image templates do not currently support automatic shutdown when idle. To avoid using more of your compute quota, save your work and stop the environment manually when you finish.

**What happens after automatic shutdown**

- **Environment status**: The status changes to **Stopped**. The environment releases its compute resources and stops consuming card-hours or core-hours.
- **Processes and data**: Shutdown interrupts running processes. Saved data in `/mnt/workspace` and `/home` is retained. Data in other directories is deleted. Save important files to these persistent directories regularly.
- **Reconnecting**: On the **Your Environments** page, find your environment and click **Start**. Reconnect once it starts.

## 3.2 Environment Lifecycle Management

A CANNLab environment can be in any of the following states:

| State | Description | Consumes Compute Quota (Card-Hours or Core-Hours) |
|:---|:---|:---|
| **Running** | The environment is running and ready for development. | Yes |
| **Stopped** | The environment is stopped. Data in `/mnt/workspace` and `/home` is retained. | No |
| **Abnormal** | If the environment has a problem and **Restart** is available, try restarting it first. If no compute resources are available, try again later. | No |
| **Deleted** | The environment has been deleted. Its data cannot be recovered. | - |

**Operations:**

- **Stop**: Manual shutdown and automatic shutdown due to inactivity or quota exhaustion both release compute resources and stop card-hour or core-hour consumption. Saved data in `/mnt/workspace` and `/home` is retained. Data in non-persistent directories is deleted. See Section 3.1.4 for the idle shutdown rules.
- **Start**: Start a stopped environment. When you stop an environment and start it again, the platform must allocate compute resources again.
- **Restart**: The environment retains its allocated compute resources during the restart. Save your work, then find the environment on the **Your Environments** page and select **Restart**. Reconnect once the status returns to **Running**.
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

CANNLab automatically configures SSH keys for your linked AtomGit account. With the repository’s SSH URL, you can run `git clone` without entering a password if you have read access to the repository. If you have write access to the target branch, you can also run `git push` without entering a password.

### 3.4.3 Switch Project Directory

- WebIDE: Select **File** > **Open Project**, then select the repository directory.
- VS Code: Select **File** > **Open Folder**, then select the repository directory.

### 3.4.4 Branch Management

When creating an environment, you can select one branch to clone automatically. To work on another branch later, switch to it manually.

## 3.5 Image Management

CANNLab creates environments from preconfigured images that include the CANN package, the Ascend C Toolkit operator development plugin, PyPTO Toolkit, and the CANNBot AI coding assistant. This section explains how to check and update the components in an image.

### 3.5.1 View Current Image Version

**Method 1:** On the **Your Environments** page in CANNLab, hover over **Template/Spec** to view the details.

**Method 2:** Run the following command in the environment

```bash
cat /home/developer/image-version.txt
```

### 3.5.2 Image Version Update

Choose the update method that suits your needs.

| Scenario | Operation Method |
|:---|:---|
| Need a fresh environment | Back up your data, stop and delete the current environment, then create a new one. |
| Upgrade CANN package only | Use the "CANN Package Upgrade" button |
| Upgrade operator plugin only | Search for the plugin name in "Extensions" and update |

> **Note:** Direct image upgrade is not currently supported.

### 3.5.3 Check and Upgrade the Preinstalled CANN Package

The CANN package provides the core software stack for Ascend AI processors and is preinstalled in the environment.

#### 3.5.3.1 Check CANN Version

CANNLab preinstalls CANN in `/home/developer/Ascend`. For manual installations of CANN 9.0.0, the default installation directory is `/usr/local/Ascend` for root and `${HOME}/Ascend` for non-root users. The following examples use the preinstalled version of CANN.

Read the version information file to confirm the exact CANN version.

```bash
cat /home/developer/Ascend/ascend-toolkit/latest/opp/version.info
```

To check the CANN environment variables in the current terminal, run the following command. The paths may contain `latest`, so the environment variables alone may not identify the exact version.

```bash
env | grep ASCEND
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

1. Connect to your CANNLab environment through WebIDE or VS Code. Run `uname -m` in the remote terminal to identify the CPU architecture.
2. On the [CANN download page](https://www.hiascend.com/en/cann/download), select the target version and download the Toolkit package for that CPU architecture. If you need an ops package, choose one that matches both the target chip and the Toolkit version.
3. Upload the packages to your CANNLab environment. Follow the installation guide for your target version to install the packages and configure the environment variables. For example, see the [CANN 9.0.0 installation guide](https://www.hiascend.com/doc_center/source/en/CANNCommunityEdition/900/softwareinst/instg/instg_0054.html).
4. Check that the `version` field in the installation information file matches your target version. The following command assumes that you installed CANN 9.0.0 as a non-root user in the default directory. If you used a custom directory, replace `${HOME}/Ascend` with the actual installation directory.

   ```bash
   cat "${HOME}/Ascend/cann/$(uname -m)-linux/ascend_toolkit_install.info"
   ```

In addition to the CANN package, the image includes tools that streamline tasks such as operator development and performance tuning.

### 3.5.4 Built-in Development Tools

The environment comes with several tools to help you develop more efficiently.

#### 3.5.4.1 Ascend C Toolkit (Operator Development Plugin)

Pre-installed in the cloud development environment, providing:

| Feature | Description |
|:---|:---|
| **Project Creation** | One-click creation of pyasc operators and standard custom operators |
| **Compilation & Execution** | Visual compilation and execution, supports chip type configuration (A2/A3) |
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

#### 3.5.4.3 CANNBot AI Coding Assistant

In CANNLab, you can describe coding tasks to CANNBot in natural language using either the terminal or the VS Code extension.

**Using the terminal**

Use the CANNBot CLI in your CANNLab environment's terminal. For instructions on signing in, starting a session, and switching models, see the [CANNBot terminal user guide (Chinese)](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNBot/user-guide/README.md).

**Using the VS Code extension**

Use the CANNBot Toolkit extension to interact with the coding assistant through a graphical interface in VS Code. For installation and usage instructions, see the [CANNBot Toolkit extension user guide (Chinese)](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNBot/CANNBot-User-Guide.md).

**Updating the extension**

After connecting to your environment, open the **Extensions** view in VS Code and search for `CANNBot Toolkit`. If an update is available, click **Update**. To install future updates automatically, enable **Auto Update** on the extension's details page.

## 3.6 Check and Upgrade Environment Drivers

### 3.6.1 Check Driver Version

The current driver versions are **25.5.0 (A2) and 25.5.5 (A3)**, located at `/usr/local/Ascend/driver`.

```bash
cat /usr/local/Ascend/driver/version.info | grep Version
```

### 3.6.2 Driver Version Upgrade

Users cannot currently upgrade their environment drivers themselves. The platform plans all driver upgrades centrally.

## 3.7 Using VS Code to Connect

You can connect to a CANNLab environment from your local installation of VS Code. The first time you open VS Code from the CANNLab web page, VS Code prompts you to install **CANNLab Dev Space** or **Remote - SSH** if either extension is missing. Accept the prompts, and VS Code automatically installs the missing extensions.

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

1. In the status bar at the bottom of VS Code, click the **CANNLab Dev Space** account entry that shows your username.

   ![CANNLab Dev Space account entry in the VS Code status bar](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/37_vscode_logout1.png)

2. On the **AtomGit Sign In** tab that opens, click **Sign Out**.

   ![Sign Out button on the AtomGit Sign In tab](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/38_vscode_logout2_en.png)

### 3.7.5 Reset the Cloud Environment's SSH Credentials

In the CANNLab Dev Space extension in VS Code, open the menu for the environment and select **Reset SSH Credentials**.

![Reset SSH Credentials command in the CANNLab Dev Space environment menu](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/39_vscode_reset_ssh_en.png)
