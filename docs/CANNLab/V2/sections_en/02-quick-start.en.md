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

3. In the left sidebar, select **Your Environments**, then click **New Environment** to create an NPU environment

   ![CANNLab Entry](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/02_cannlab_create_en_v2.png)

   Choose an A2 or A3 environment, then select a template and the NPU specifications you need.

   ![CANNLab Entry](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/03_cannlab_createnpuenv_en_v2.png)

   The NPU environment starts automatically after creation. On the **Your Environments** page, you can start, stop, or delete the environment, connect to it, and upgrade its CANN package.

   ![CANNLab Entry](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/04_cannlab_trnon_connectenv_en_v2.png)

4. You can create a CPU environment by following the same steps.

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
> - If the page freezes or the connection drops, try stopping the environment and starting it again.

#### 2.2.2.2 Local VS Code Connection

1. Click **Connect**, then select **Visual Studio Code (local)**
2. The first time you connect, follow the prompts to install the CANNLab Dev Space and Remote - SSH extensions
3. Click the plugin icon, then click **Sign In** and authorize access with your AtomGit account in the browser.

   ![VS Code Plugin Login](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/07_vscode_login_en.png)

4. After signing in, find the running environment you want to connect to. Click the plug icon to its right (labeled **Open in Current Window** on hover) to connect in the current VS Code window

   ![VS Code Remote Connection](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/08_vscode_connect_en.png)

5. Click the plugin icon -> "Install" -> Select **"Linux"** -> "Trust folder and continue"

6. After successful connection, you will see the following window:

   ![VS Code Connected Window](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/09_vscode_connected_en_v2.png)

## 2.3 Verification

After successful connection (whether using WebIDE or VS Code), run the following commands in the terminal to verify the environment:

```bash
# View NPU information
npu-smi info

# View CANN version
env | grep ASCEND

# View image version
cat /home/developer/image-version.txt
```
