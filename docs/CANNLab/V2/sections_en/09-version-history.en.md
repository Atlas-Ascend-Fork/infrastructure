## 9.1 Version History

### November 2026

- **[2026/11/09]** Version 1107 released with the following features:
  - Environment management supports "restart": resources are not released during restart, enabling self-service recovery within seconds after an "abnormal" environment status
  - Environment management provides environment "collaboration": supports environment sharing and collaborative use via WebIDE access, with up to 5 users
  - Added idle detection to supported images. Each instance using one of these images runs its own process to determine whether it is idle. CPU environments shut down automatically after more than 3 days of continuous inactivity, and single-card NPU environments shut down automatically after more than 30 minutes of continuous inactivity.
  - Added the "CANN Resource Monitor" plugin in the image: monitors CPU, memory, and disk of the environment container, with pop-up alerts when thresholds are exceeded to prevent environment failures caused by resource overload
  - Optimized slow downloads of plugins such as CANNWork and Ascend C Toolkits in the WebIDE environment, enabling minute-level updates
  - Limited single-file upload and download sizes in the WebIDE environment (max 80M for download, max 50M for upload)

### October 2026

- **[2026/10/20]** Version 1030 released with the following features:
  - Super portal: built-in [cann-judge](https://cannjudge.cn/home) portal, providing competition-training integration and supporting cann-judge operator development exercises on this platform
  - With a supported image, a single-card NPU environment shuts down automatically after more than 30 minutes of continuous inactivity.

### September 2026

- **[2026/09/30]** Version 930 released with the following features:
  - Super portal: built-in [cann-learning-hub](https://gitcode.com/cann/cann-learning-hub), providing learning-training integration and supporting on-platform tutorial execution

### August 2026

- **[2026/08/31]** Version 830 released with the following features:
  - Added split-image environments: one CPU + one NPU environment with shared data, enabling CPU development and NPU verification
  - The default user for the 950 simulation (CPU) environment changed from `root` to `developer`.
  - Enhanced image capabilities: ①Added built-in triton-ascend and tilelang wheel packages; ②Upgraded built-in development plugins; ③ The image preconfigures `user.name` and `user.email` in `~/.gitconfig`, so users do not need to set them manually.
- **[2026/08/03]** CANNLab new version fully launched:
  - Single-account access: Use CANNLab with your GitCode account without signing in to Huawei Cloud separately.
  - Enhanced user experience: Added "CANNLab" entry on CANN homepage to access environments, launched "Help Documentation"
  - VS Code connection: Upgraded to CANNLab Dev Space plugin

### July 2026

- **[2026/07/22]** Enhanced NPU single-card and CPU image capabilities: Added built-in Jupyter functionality, supporting notebook execution
- **[2026/07/04]** A3 NPU environment driver upgraded to HDK25.5.5, mainly fixing A3 graph mode card drop issue and dvpp file access causing container restart issue

### June 2026

- **[2026/06/24]** NPU and CPU image packages updated, supporting `/mnt/workspace` and `/home` directory persistence with 200G disk size; supports the "CANN Package Upgrade" feature
- **[2026/06/12]** May version released:
  - New features: Supports `/mnt/workspace` and `/home` directory persistence, both with 200G disk size
  - Bug fix: Fixed issue where codearts-server process being killed prevented WebIDE page access
  - Others: Built-in pre-commit to support code standard checking requirements; upgraded torch_npu version to fix issues

### May 2026

- **[2026/05/15]** Added support for linking GitCode and Huawei Cloud accounts. After linking your accounts once, you can use CANNLab without signing in to Huawei Cloud separately.

### April 2026

- **[2026/04/30]** April version released with the following features:
  - Image package upgraded to support CANN 9.0.0 official version
  - The image includes the nnal package and now comes with gcc-13 preinstalled.
- **[2026/04/21]** Added support for A3 and 950 simulation (CPU) environments. Updated the built-in operator development plugin huawei-op-devtools-vscode-plugin to version 1.2.9.
- **[2026/04/14]** CANNLab March version released with the following features:
  - Image package upgraded with built-in npm and tmux tools
  - Added "CANN Package Upgrade" feature
  - Added GitCode repository permission authorization mechanism: automatically configures git ssh public/private keys based on GitCode account binding, enabling password-free git clone/push operations
  - 【Local VS Code scenario】Huawei Developer Space plugin version 1.3.0 released, fixing known issues
  - 【Operator development plugin】huawei-op-devtools-vscode-plugin version 1.2.7 released

### March 2026

- **[2026/03/23]** February version released with the following features:
  - Image package upgraded, fixing git configuration, adding liblzma-dev system package, and upgrading pip
  - 【Operator development plugin】Built-in operator development plugin (Huawei OP DevTools) version 1.2.5 released
  - 【Local VS Code scenario】Huawei Developer Space plugin version 1.2.1 released, optimizing local VS Code connection to computing platform by extending idle timeout from 2 hours to 24 hours

### February 2026

- **[2026/02/14]** Added support for different image version selection, image package includes built-in opencode
- **[2026/02/09]** CANNLab launched for the CANN community. Access to the platform no longer requires joining the beta whitelist. See Section 3.1.3 for the current access requirements for 8-card A2 and A3 environments.

### January 2026

- **[2026/01/30]** January public beta version launched with data persistence capability, a time-limited quota of 100 card-hours, and local VS Code support (blue zone portable use only), with the following optimizations:
  - Login verification prompts "Enable two-factor authentication", with option to disable reminder for 30 days
  - Supports WebIDE multi-window operation (up to 3 windows)

### December 2025

- **[2025/12/15]** Closed beta version launched, GitCode opened "Cloud Development" entry, whitelist-based beta testing
