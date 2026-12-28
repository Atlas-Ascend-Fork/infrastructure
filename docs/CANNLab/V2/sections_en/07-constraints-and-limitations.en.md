## 7.1 Constraints and Limitations

| Constraint | Description |
|:---|:---|
| **Browser** | Chrome latest version recommended; Firefox is not supported |
| **User Permissions** | The operating user is `developer`. Direct `root` login is not supported. You can switch to `root` via the `sudo` command |
| **Container Usage** | Running a Docker daemon inside a CANNLab environment to start other containers (Docker in Docker, or DinD) is not supported |
| **NPU Resources** | You can apply for one NPU resource and one CPU resource. Direct switching of resource types is not supported |
| **Image Upgrade** | Direct image upgrades are not currently supported. Back up your data, stop and delete the current environment, then create a new one using the desired image. |
| **Driver Upgrade** | Users cannot currently upgrade the drivers in their own environments. The platform plans all driver upgrades centrally. |
| **File Size** | In WebIDE, each uploaded file must not exceed 50 MB, and each downloaded file must not exceed 80 MB |
| **WebIDE Multi-window** | Up to 3 WebIDE work windows can be opened simultaneously in the same environment; exceeding this limit shows a "Connection preempted" prompt |
| **Environment Collaboration** | Environment collaboration supports up to 5 users simultaneously |
| **Plugin Idle Logout** | The local VSCode plugin automatically logs out after 24 hours of inactivity; you need to log in and authorize again |
| **Idle Auto-shutdown** | For images that support automatic shutdown when idle, a single-card NPU environment is automatically shut down after more than 30 minutes of continuous inactivity, and a CPU environment after more than 3 days (72 hours) of continuous inactivity. 8-card NPU environments do not support automatic shutdown when idle. See Section 3.1.4 for details. |
| **Multiple Computer Connection** | VSCode does not support connecting to the same environment from multiple computers simultaneously |
| **NPU Model Switching** | Direct switching between A2 and A3 is not supported. To switch, back up important data first, then stop and delete the current environment, and create an environment of the required type. |

> **Note:** The above constraints may change with platform version updates. Please follow CANN community news for the latest information.
