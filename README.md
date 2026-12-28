# Infrastructure SIG介绍

简体中文 | [English](./README_en.md)

欢迎来到CANN社区 🎉

本仓库用于托管CANN社区基础设施团队的公开信息，包括不限于：会议日程，成员信息，服务文档和配置等信息

## 我们的愿景

CANN社区基础设施聚焦为CANN相关的开源项目提供易用，高效，安全的开发者和用户服务

### 我们的行为准则

为了更好，更高效的服务好CANN社区和我们的用户：

- 我们会以[opensourceinfra](https://opensourceinfra.org/) 的理念治理CANN社区的基础设施
- 我们的运作践行[four open 哲学](https://openinfra.org/four-opens/)

## 服务列表

请参看[服务列表](docs/services.md)

## 目录结构

```text
docs/       # 各服务的使用文档与配置说明，按服务名分目录（CANNLab、CANNBot、ci、cla、robot、SC 等）
.agent/     # AI 技能资产（门禁 CI 排障等技能，供 CANNBot 与 AI 代理加载，也可人工阅读）
.gitcode/   # Issue/PR 模板与 CI 流水线（workflows）定义
.infra/     # 基础设施运行配置（如 robot.yaml）
config/     # 仓库自动化配置（如 bot-issue-manage.yaml）
tools/      # 辅助工具集（如 OSSinfo_extraction）
```

## 代码仓库

下面列出了基础设施团队维护的代码仓，如果您有兴趣或有任何疑问，欢迎通过对应仓库的issue和我们联系

| 项目名称 | 项目功能 | 代码仓 | 联系人 |
| - | - | - | - |
| infrastructure | 社区基础设施信息与文档 | [仓库链接](https://gitcode.com/cann/infrastructure) | Infrastructure SIG |

## 联系我们

如果您对本仓库内容或基础设施提供的服务有任何疑问，欢迎在本仓库的issue中提问，我们会尽快回复

也欢迎通过参与我们的[例会](https://meeting.osinfra.cn/cann/)和我们交流
