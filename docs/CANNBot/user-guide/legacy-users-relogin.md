# 旧用户升级：重新登录并直接使用 cannbot-cli

这篇文档面向从 `1.1.2` 及更早版本升级到 `1.2.2` 的用户，说明内置智能体 `cannbot-cli` 的登录方式变化，以及升级后如何重新登录、直接使用 `cannbot-cli`。

## 认证方式的变化

内置 `cannbot-cli` 的认证方式经历过几次调整：

| 版本 | 内置 `cannbot-cli` 的认证方式 |
| --- | --- |
| `1.1.2` 及更早 | 运行内置 CLI 的 `connect` 命令（旧版可执行文件为 `cannbot`，即 `cannbot connect`）输入 API vkey，由 CLI 直接向 CANNBot 认证接口换取访问令牌，并把凭据保存在 CLI 自己的认证存储、写入全局模型配置 |
| `1.2.2` | 直接读取共享数据库里的刷新令牌，自行调用 v2 刷新接口并直连 CANNBot 网关；`connect` 命令已移除 |

`connect` 命令的移除导致对 `1.1.2` 及更早的旧用户来说：

- 旧的 `connect` 命令已不可用，之前用 `connect` 保存的 vkey 和凭据也不再被使用；
- 升级后改为在 CANNBot 界面登录一次，把刷新令牌写入共享数据库；

## 步骤

### 1. 升级到最新版本

手动升级，或启动 `cannbot` 时在自动更新提示里选择 `1`：

```bash
npm install -g cannbot
```

确认版本（应为 `1.2.2` 或更高）：

```bash
cannbot -v
```

升级会同时更新界面 `cannbot` 与内置智能体 `cannbot-cli`，无需单独升级智能体。登录前请先关闭其它正在运行的 CANNBot 实例，避免多个实例同时刷新令牌。

### 2. 启动界面并重新登录

```bash
cannbot
```

- 即使标题行右上角已经显示你的用户名，也建议先 `/logout` 再重新登录一次，确保共享库里有可用刷新令牌。
- 需要登录时，在输入框执行 `/login` 走浏览器授权；浏览器不可用时改用 `/gitcode-token` 粘贴 GitCode 访问令牌。
- 登录成功后，标题行右上角会显示当前登录用户。

![登录状态](images/login-status.png)

### 3. 直接使用 cannbot-cli

在界面里：执行 `/harness` 选择 `cannbot`，再用 `/new` 新建会话即可。

脱离界面直接运行（新能力）：`cannbot-cli` 会自动从共享库读取刷新令牌并换取访问令牌：

```bash
cannbot cli            # 启动内置 cannbot-cli
cannbot cli <子命令>   # 参数透传给内置 cannbot-cli
cannbot <子命令>       # 其它非保留子命令同样转发给内置 cannbot-cli
```

注意：旧的 `connect` 命令（旧版为 `cannbot connect`）已移除，不要再尝试用它登录或配置 vkey。

## 登录凭据与安全

- 刷新令牌加密保存在 `~/.cannbot-tui/db/cannbot.db`，并与当前设备绑定；换机器、重装系统或更换系统用户后需要重新登录。
- 其它第三方智能体（`opencode`、`codex`、`hermes`、`claude code`）仍只拿到本实例的随机访问 key，由本地网关转发时替换，不会拿到真实访问令牌。
- 请把整个 `~/.cannbot-tui/` 目录视为敏感数据，分享日志或截图前先检查内容。

更完整的数据目录、备份与重置说明见[数据目录与升级](data-and-upgrade.md)。

## 常见问题

- **直接运行仍提示“未登录 CANNBot，请先登录”，或模型列表显示为未登录占位模型**：说明共享库里没有可用的刷新令牌，回到界面执行一次 `/login`（或 `/gitcode-token`）。
- **一直刷新失败或提示解密失败**：确认当前与登录时是同一台机器、同一系统用户；不要删除 `~/.cannbot-tui/db/cannbot.db`，否则需要重新登录。
- **想清空登录态**：在界面执行 `/logout`，不要手工删除数据库文件；需要彻底重置时按[数据目录与升级](data-and-upgrade.md)的说明操作。
- **`connect` 命令还能用吗**：不能，该命令已被移除（旧版为 `cannbot connect`）；改用 CANNBot 界面登录（`/login` 或 `/gitcode-token`）。
