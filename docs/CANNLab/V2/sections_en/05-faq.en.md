## 5.1 Environment Creation Issues

### Q1: Insufficient resources when creating an environment

**【Troubleshooting】** The resource pool has insufficient capacity. Choose another available specification on the **New Environment** page.

## 5.2 WebIDE Connection Issues

### Q1: WebIDE intermittently prompts "Network unstable, webide recovering, please wait (28 seconds)"

While using WebIDE, the following error appears intermittently:

![Network Unstable Prompt](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/10_webide_network_unstable.png)

**【Root Cause】**
Network instability causes the connection between the WebIDE client and server to disconnect.

**【Troubleshooting】** Follow these steps to check your network connection.

- If you use a proxy or VPN, **temporarily disable it and try again** to see whether the connection is restored.
- Try changing the network environment, such as switching from Wi-Fi to wired network, or testing with a mobile hotspot.
- Try opening WebIDE in a different browser. Chrome is recommended.
- If none of the steps above resolves the issue, follow the instructions in [Report an Issue](https://gitcode.com/org/cann/cannlab/docs/issue-feedback) to submit the current page URL and a screenshot of the error.

### Q2: During use, the page suddenly prompts: "WebIDE environment preparing, approximately 1-2 minutes, please wait patiently"

![WebIDE Preparing](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/11_webide_preparing.png)

**【Possible Cause】**
Resource-intensive tasks can exhaust the available CPU or memory, causing the `codearts-server` process to exit and preventing WebIDE from connecting.

**【Troubleshooting】**

Check your local network and confirm that the environment is **Running** on the **Your Environments** page. If the status is **Stopped** or **Abnormal**, follow the instructions in Section 3.2 and try again.

If WebIDE is still preparing the environment, press F12 to open the browser's developer tools. Select the **Network** tab, press F5 to reload the page, and check whether the `shim` request remains in the `Pending` state.

![Shim Interface Pending](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/12_webide_network_pending.png)

Try connecting to the same environment in VS Code. If VS Code also fails to connect, skip the service process check below and follow the steps under “Neither WebIDE nor VS Code can connect” in Section 5.3, Q2.

If VS Code connects, run the following command in the remote terminal to check for the WebIDE service process:

```bash
ps -ef | grep '[c]odearts-server'
```

- If the command returns no output and shows no errors, it found no `codearts-server` process. Use either recovery method below.
- If the service process is running, do not start another instance. If WebIDE still cannot connect, remove sensitive information from the page URL and error screenshot and submit them as described in [Report an Issue](https://gitcode.com/org/cann/cannlab/docs/issue-feedback).

**【Recovery Methods】**

- Method 1: Start the service manually in the VS Code remote terminal.

  ```bash
  ~/codearts/bin/codearts-server --without-connection-token --locale zh-cn --port 8888 --host 127.0.0.1 >~/code-server.log 2>&1 &
  ```

  Run the process check again. Once you confirm that `codearts-server` is running, refresh the WebIDE page. If the process fails to start, check the startup log at `~/code-server.log`.

- Method 2: If **Restart** is available, save your work and restart the environment as described in Section 3.2. Once the service starts, reconnect to WebIDE.

**Note:** Restarting the environment interrupts running processes. Saved data in `/mnt/workspace` and `/home` is retained, and data in non-persistent directories is cleared. Save important data to persistent directories before restarting.

### Q3: WebIDE reports an unstable network or a preempted connection

**Unstable network**

![Network Connection Unstable](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/14_webide_conn_error.png)

1. Check your local network connection. Once it is stable, click **Reconnect**.
2. If you still cannot connect, sign out of AtomGit and sign back in. Reopen CANNLab and connect to WebIDE again.

**Connection preempted**

![Connection Preempted](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/13_webide_preempted.png)

A single instance supports up to 3 WebIDE windows. If more than 3 windows are opened at the same time, this prompt appears.

Check whether multiple browser windows or tabs are connected to the same environment. Save your work, close any WebIDE windows or tabs you no longer need, and click **Reconnect** in the window you want to use.

If the steps for your error do not restore the connection, follow the instructions in [Report an Issue](https://gitcode.com/org/cann/cannlab/docs/issue-feedback).

## 5.3 VS Code Connection Issues

### Q1: How do I reconnect VS Code, and when do I need to authorize access through AtomGit again?

The **24-hour** inactivity timeout applies only to your CANNLab Dev Space sign-in session. A network interruption or an environment shutdown can disconnect SSH even while you are signed in.

1. **Check the environment status.** On the **Your Environments** page in CANNLab, check whether the environment is running. If it shut down automatically due to inactivity, click **Start** and wait for it to start before reconnecting. See Section 3.1.4 for the idle shutdown rules.
2. **Reconnect over SSH.** If the environment is running, check whether your computer recently woke from sleep and whether your network and proxy connections are stable. Then reconnect to the environment in CANNLab Dev Space.
3. **Authorize access again if prompted.** The extension signs you out after 24 hours of inactivity. If prompted when reconnecting, sign in with your AtomGit account and authorize access again. If you need to sign in after just 2 hours of inactivity, check for extension updates. Older versions use a 2-hour timeout.

### Q2: Troubleshoot a failed VS Code connection

**【Symptoms】** VS Code cannot connect to the CANNLab environment.

![WebSocket Connection Failed](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/15_vscode_websocket_error.png)

![WebSocket Connection Failed 2](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/16_vscode_websocket_error2.png)

**【Troubleshooting】**

Check your local network and confirm that the environment is **Running** on the **Your Environments** page. If the status is **Stopped** or **Abnormal**, follow the instructions in Section 3.2 and try again. Then try connecting to the same environment in WebIDE.

**Neither WebIDE nor VS Code can connect**

1. If the environment is still inaccessible and **Restart** is available, make sure it is safe to interrupt running tasks, then restart the environment as described in Section 3.2. Skip this step if you have already tried restarting.
2. Once the status returns to **Running**, retry both WebIDE and VS Code. If neither can connect or the environment does not recover, follow [Report an Issue](https://gitcode.com/org/cann/cannlab/docs/issue-feedback) and include the environment status, page URL, error screenshots, and any available logs. Remove sensitive information first as described in Section 6.1.

**Only VS Code fails to connect**

1. For a first connection, follow Section 2.2.2.2 to check that CANNLab Dev Space and Remote - SSH are installed and that you have authorized access. If you have connected before, close the remote connection (see Section 3.7.3) and reconnect.
2. If VS Code still cannot connect, press `F1` in your local VS Code window to open the Command Palette. Run `Remote-SSH: Show Log` and copy the error messages from the failed connection attempt.
3. Try reinstalling the Remote - SSH extension. Make sure it is enabled, then reconnect.
4. If the problem persists, remove sensitive information from the log as described in Section 6.1. Follow the instructions in [Report an Issue](https://gitcode.com/org/cann/cannlab/docs/issue-feedback) to submit the relevant log entries and mention that WebIDE can connect to the same environment.

### Q3: Could not establish connection (multiple computers connected)

**【Symptoms】** The SSH connection drops and repeatedly reconnects after initially connecting to the environment.

![Connection error prompt in VS Code](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/17_vscode_connect_err_1.png)

Error log: `ssh: connect to host 127.0.0.1 port 20022: Connection refused`

![SSH connection refused in the VS Code log](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/18_vscode_connect_err_2.png)

**【Possible Cause】** When multiple computers connect to the same environment through CANNLab Dev Space, the SSH connection may drop or reconnect repeatedly. The `Connection refused` message alone does not establish that multiple computers are connected.

**【Troubleshooting】** If other computers are connected to this environment, close the remote connection on each of them (see Section 3.7.3). Reconnect only from the current computer. If no other computer is connected or the problem persists, follow Q2 in this section.

### Q4: Could not establish connection (Bad permissions)

**【Symptoms】**
Error log: `Bad permissions. Try removing permissions for user: \Everyone (S-1-1-0) on file C:/Users/xxxxx/.ssh/config`

**【Troubleshooting】**

1. In your local VS Code window, click the gear icon in the lower-left corner and open **Settings**.
2. On the **User** tab, search for `@id:remote.SSH.configFile` to locate **Remote.SSH: Config File**.
3. Check the file path in the error log to confirm that VS Code is using the SSH configuration file generated by CANNLab Dev Space.
   - If the path is incorrect, enter the correct absolute path in this setting and reconnect. For example, on Windows, use `C:\Users\xxx\.atomgitdevenv\.ssh\config`, replacing `xxx` with your Windows username.
   - If the path is correct but you still see `Bad permissions`, check the permissions of the file listed in the error log.

![SSH configuration file path in VS Code settings](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/19_vscode_settings.png)

## 5.4 Other Issues

### Q1: Header files cannot be found when compiling operators

**【Troubleshooting】** Choose the command that matches the CANN installation you want to use. Run it in your current terminal to load the environment variables, then recompile in the same terminal.

**CANN preinstalled by CANNLab**

```bash
source /home/developer/Ascend/ascend-toolkit/set_env.sh
```

**Manually installed CANN**

Use the `set_env.sh` script from your installation directory. The following example assumes you installed CANN 9.0.0 as a non-root user in the default directory.

```bash
source "${HOME}/Ascend/cann/set_env.sh"
```

### Q2: Cannot find the code project directory

**【Troubleshooting】**

1. Run `ls /mnt/workspace` in the environment terminal to look for the repository directory.
2. If the directory is missing, check whether you added the repository for preloading when you created the environment (see Section 3.4.1).
   - **If you did not add it**, CANNLab does not clone it automatically. Run `cd /mnt/workspace`, then use `git clone` with the repository’s SSH URL to clone it manually (see Section 3.4.2).
   - **If you added it**, check that the repository URL is correct and that your account has read access. If both checks pass but CANNLab did not clone the repository, follow the instructions in [Report an Issue](https://gitcode.com/org/cann/cannlab/docs/issue-feedback) to submit an issue.
