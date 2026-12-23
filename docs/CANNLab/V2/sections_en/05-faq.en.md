## 5.1 Environment Creation Issues

### Q1: Insufficient resources when creating an environment

**【Troubleshooting】** The current resource pool has no available resources. Try a different compute specification.

## 5.2 WebIDE Connection Issues

### Q1: A periodic prompt appears: "Network unstable, webide recovering, please wait (28 seconds)"

The following error appears every few seconds when entering WebIDE:

![Network Unstable Prompt](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/10_webide_network_unstable.png)

**【Root Cause】**
Network instability causes the connection between the WebIDE client and server to disconnect.

**【Troubleshooting】** Follow these steps to check your network connection.

- If you use a proxy or VPN, **temporarily disable it and try again** to see whether the connection is restored.
- Try changing the network environment, such as switching from Wi-Fi to wired network, or testing with a mobile hotspot.
- If none of the steps above resolves the issue, follow the instructions in [Report an Issue](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNLab/V2/sections_en/06-issue-feedback.en.md#61-report-an-issue) to submit the current page URL and a screenshot of the error.

### Q2: During use, the page suddenly prompts: "WebIDE environment preparing, approximately 1-2 minutes, please wait patiently"

![WebIDE Preparing](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/11_webide_preparing.png)

**【Root Cause】**
High-load tasks can exhaust the available CPU or memory, causing the `codearts-server` process to terminate and preventing WebIDE from connecting.

**【Troubleshooting】**

- Open browser developer tools with F12, click the "Network" tab, press F5 to refresh the page, and check whether the shim interface is pending and cannot be called.

![Shim Interface Pending](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/12_webide_network_pending.png)

- Try connecting with VS Code. If it connects successfully, the `codearts-server` process has stopped. Use one of the recovery methods below.
- If VS Code also fails to connect, follow the steps in [Report an Issue](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNLab/V2/sections_en/06-issue-feedback.en.md#61-report-an-issue) and include the current page URL and a screenshot of the error so the support team can investigate the issue on the server side.

**【Recovery Methods】**

- Method 1: Restart the process manually from the VS Code SSH terminal.

  ```bash
  ~/codearts/bin/codearts-server --without-connection-token --locale zh-cn --port 8888 --host 127.0.0.1 >~/code-server.log 2>&1 &
  ```

  Verify that the process is running.

  ```bash
  ps -ef | grep codearts-server
  ```

  Once the process is running, refresh the page to restore the WebIDE connection.
- Method 2: Stop the environment, then start it again. The process restarts automatically.

### Q3: Popup error: "Cloud development environment network connection is unstable. You can try reconnecting (or restarting) to restore the connection."

![Network Connection Unstable](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/14_webide_conn_error.png)

**【Troubleshooting】**

1. Check that your network meets the platform's network access requirements.
2. Click **Reconnect**.
3. If the AtomGit cache has expired or been cleared, sign out of AtomGit, sign back in, and reopen CANNLab.
4. If you still cannot reconnect, report the connection failure as described in [Report an Issue](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNLab/V2/sections_en/06-issue-feedback.en.md#61-report-an-issue).

**Additional WebIDE screenshot showing a preempted connection**

![Connection Preempted](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/13_webide_preempted.png)

## 5.3 VS Code Connection Issues

### Q1: VS Code disconnects after a period of inactivity and requires AtomGit authorization again

**【Symptoms】**
After VS Code disconnects, reconnecting requires you to sign in to AtomGit and authorize access again.

**【Root Cause】**
VS Code connects to the server through Remote-SSH. If the network drops, you may need to reconnect. The extension signs you out after 24 hours of inactivity. In normal use, activity within that period keeps the connection active.

**【Troubleshooting】**

- If VS Code frequently disconnects, check for network interruptions caused by computer sleep, unstable proxy settings, or other network issues.
- If reconnecting still redirects you to AtomGit to sign in, check that you have the latest extension version. Older versions sign out after 2 hours of inactivity.

### Q2: Troubleshoot a failed VS Code connection

**【Symptoms】** VS Code shows `Connection failed` in the lower-right corner.

![WebSocket Connection Failed](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/15_vscode_websocket_error.png)

![WebSocket Connection Failed 2](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/16_vscode_websocket_error2.png)

**【Troubleshooting】**

1. If this is your first connection, check the CANNLab Dev Space and Remote-SSH configuration.
2. If you have connected before:
   - Close the SSH connection and reconnect.
   - Try connecting through WebIDE. If WebIDE also fails, stop the environment and start it again.
   - If WebIDE connects, the environment is working. Follow the instructions in [Report an Issue](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNLab/V2/sections_en/06-issue-feedback.en.md#61-report-an-issue) and include the VS Code connection error log.
3. If the issue persists, uninstall the Remote-SSH extension and try connecting again.

### Q3: Could not establish connection (multiple computers connected)

**【Symptoms】** The SSH connection drops and repeatedly reconnects after initially connecting to the environment.

![Connection error prompt in VS Code](https://raw.gitcode.com/user-images/assets/8739409/b04ac410-3a76-44b6-ba48-2383833f6894/image.png)

Error log: `ssh: connect to host 127.0.0.1 port 20022: Connection refused`

![SSH connection refused in the VS Code log](https://raw.gitcode.com/user-images/assets/8739409/4a345337-2919-425d-916a-0284490ea76b/image.png)

**【Root Cause】** VS Code does not support connecting to the same environment from multiple computers at the same time.

**【Troubleshooting】** Close the connection on one of the computers.

### Q4: Could not establish connection (Bad permissions)

**【Symptoms】**
Error log: `Bad permissions. Try removing permissions for user: \Everyone (S-1-1-0) on file C:/Users/xxxxx/.ssh/config`

**【Troubleshooting】**

1. Click the gear icon in the lower-left corner of VS Code and open **Settings**.
2. Search for `remote ssh` and add the path to the SSH configuration file, for example `C:\Users\xxx\.atomgitdevenv\.ssh\config`

![SSH configuration file path in VS Code settings](https://raw.gitcode.com/user-images/assets/8739409/2631ef06-469b-4b20-8559-c4f9ecdf17fd/image.png)

## 5.4 Other Issues

### Q1: Header files cannot be found when compiling operators

**【Troubleshooting】** Load the CANN environment variables.

```bash
source /home/developer/Ascend/ascend-toolkit/set_env.sh
```

### Q2: Cannot find the code project directory

**【Troubleshooting】** Run `ls /mnt/workspace` to check whether the code directory exists. If the repository was not cloned automatically, submit an issue as described in [Report an Issue](https://gitcode.com/cann/infrastructure/blob/master/docs/CANNLab/V2/sections_en/06-issue-feedback.en.md#61-report-an-issue).
