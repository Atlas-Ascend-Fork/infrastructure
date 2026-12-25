## 7.1 Constraints and Limitations

| Constraint | Description |
|:---|:---|
| **Browser** | Chrome latest version recommended; Firefox is not supported |
| **User Permissions** | The operating user is `developer`. Direct `root` login is not supported. You can switch to `root` via the `sudo` command |
| **Container Usage** | Running a Docker daemon inside a CANNLab environment to start other containers (Docker in Docker, or DinD) is not supported |
| **NPU Resources** | You can apply for one NPU resource and one CPU resource. Direct switching of resource types is not supported |
| **Image Upgrade** | Direct image upgrades are not currently supported. Back up your data, stop and delete the current environment, then create a new one using the desired image. |
| **Driver Upgrade** | Users cannot currently upgrade the drivers in their own environments. The platform plans all driver upgrades centrally. |

> **Note:** The above constraints may change with platform version updates. Please follow CANN community news for the latest information.
