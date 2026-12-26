## 2.1 Prerequisites

**Register an AtomGit Account**

1. Visit the [AtomGit website](https://gitcode.com)
2. Click the **"Register"** button in the upper right corner
3. Choose a registration method: phone number, email, or WeChat
4. Complete the registration process as prompted

**Environment Access**

- If you use a browser-based IDE such as Code Server, we recommend installing Chrome before you begin.
- VS Code is the only supported local IDE. Install it before you begin.

## 2.2 Operation Steps

### 2.2.1 Create an Environment

1. Go to the CANN open-source organization at https://gitcode.com/cann
2. Click the **CANNLab** tab in the navigation bar to open the CANNLab homepage

   ![CANN Open-Source Organization](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/01_cannlab_portal_en_v2.png)

3. In the left sidebar, select **Your Environments**, then click **New Environment**.

   ![New Environment button in the upper-right corner of the Your Environments page](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/02_cannlab_create_en_v2.png)

4. Select **NPU A2** or **NPU A3**, enter an **Instance Name**, then select a template and the NPU specifications. For 8-card environments, only A3 requires whitelist approval (see Section 3.1.3).

   The instance name can contain only letters, digits, and underscores. It cannot start with a digit or exceed 15 characters. For example, you can use `A2_demo`.

   ![Environment type, template, and NPU specifications on the New Environment page](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/03_cannlab_createnpuenv_en_v2.png)

5. Review the settings and confirm that you want to create the environment. The NPU environment starts automatically after creation. On the **Your Environments** page, you can start, stop, restart, or delete the environment, connect to it, and upgrade its CANN package.

   ![Running NPU environment with Stop, Connect, and More actions on the right](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/04_cannlab_trnon_connectenv_en_v2.png)

To create a CPU environment, select **CPU** in step 4, enter an instance name, select the appropriate template and CPU specifications, and confirm creation.

### 2.2.2 Use the Environment

After the environment is created successfully, click **"Connect"** and select a connection method.

| Method | Use Case | Description |
|:---|:---|:---|
| **Web IDE** | Lightweight development, cross-device use | Open directly in browser, no software installation required |
| **Visual Studio Code (local)** | Intensive development or a preference for a local editor | Requires plugins for connecting to the cloud development environment |

![Connect to the environment](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/05_cannlab_connectenv_en_v2.png)

#### 2.2.2.1 WebIDE Connection

1. Click **Connect**, then select **Web IDE**
2. Wait for the IDE to load in your browser
3. Once connected, you will see the following screen:

   ![WebIDE Connected Page](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/06_webide_connected_en.png)

> **Note**
>
> - We recommend using Chrome.
> - WebIDE supports up to **3** independent windows at a time, but we recommend using only one.
> - If the page freezes or the connection drops, check your local network and the environment status, then reconnect. If the problem persists, see Section 5.2.

#### 2.2.2.2 Local VS Code Connection

1. Click **Connect**, then select **Visual Studio Code (local)**
2. The first time you open VS Code from the CANNLab web page, VS Code prompts you to install **CANNLab Dev Space** or **Remote - SSH** if either extension is missing. Accept the prompts, and VS Code automatically installs the missing extensions.
3. Click the **CANNLab Dev Space** icon in the VS Code Activity Bar, click **Sign In**, and authorize access with your AtomGit account in the browser.

   ![VS Code Plugin Login](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/07_vscode_login_en.png)

4. Find the running environment in the list and click the plug icon (**Open in Current Window**) to start the connection.

   ![VS Code Remote Connection](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/08_vscode_connect_en.png)

5. Follow any prompts that appear in VS Code:

   - If asked to select the remote host platform, choose **Linux**.
   - If asked whether you trust the folder, grant trust only if you trust its source and contents. Otherwise, stay in Restricted Mode.

6. After successful connection, you will see the following window:

   ![VS Code Connected Window](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/09_vscode_connected_en_v2.png)

## 2.3 Verification

After connecting through WebIDE or VS Code, open a terminal to verify the environment.

Run the following command **only in an NPU environment** to view NPU information. Skip this step in a 950 simulation (CPU) environment.

```bash
npu-smi info
```

In **both NPU and 950 simulation (CPU) environments**, run the following commands to check the CANN environment variables and image version.

```bash
# Check CANN environment variables
env | grep ASCEND

# View image version
cat /home/developer/image-version.txt
```
