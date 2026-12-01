# CANN 基础设施社区任务规则

## 一、任务介绍

CANN 基础设施社区任务面向所有开源贡献者，涵盖 CANN 社区的基础设施建设：**CI 门禁工具、构建与流水线、社区机器人、平台服务、文档与合规检查**等。任务由 infrastructure SIG 发布、跟踪与验收。

> 算子类社区任务（目录结构、设计模板、验收流程）以 [cann-competitions](https://gitcode.com/cann/cann-competitions) 为准；**基础设施类任务以本文档为准**，请勿混用两套交付规范。

## 二、任务发布

1. 任务以 issue 形式发布在 [cann/infrastructure](https://gitcode.com/cann/infrastructure) 仓库，标题遵循 `[需求]: 【社区任务】xxx` 格式，使用「需求」issue 模板；
2. 任务书须完整包含：**任务概述、功能要求、验收标准（环境/性能/自验）、交付件清单、环境说明**；
3. 任务同步在[社区任务讨论区](https://gitcode.com/org/cann/discussions)发布公告，回链任务 issue。

## 三、任务认领

1. 在任务 issue 评论区回复认领，注明团队/个人名称与联系方式；
2. 认领后由基础设施团队成员确认并指派（assign）；
3. 认领后 **2 周内**需提交设计文档评审；超期未提交视为放弃，任务重新开放认领。

## 四、目录结构

```
docs/community-task/
├── README.md                              # 本规则
├── resources/
│   └── design_template.md                 # 设计文档模板
└── tasklist/                              # 设计文档提交目录
    └── {任务编号}-{TeamName}/             # 每个团队一个目录
        └── design.md                      # 设计文档（评审通过后合入）
```

## 五、交付件要求

在社区任务 IT 系统提交验收时，需逐项提交以下交付件：

| 序号 | 交付件 | 要求 |
| --- | --- | --- |
| 1 | 工具设计文档 | 1. 按[设计文档模板](./resources/design_template.md)编写；2. 以 PR 形式提交到本仓 `docs/community-task/tasklist/{任务编号}-{TeamName}/design.md`，通过 infrastructure 团队评审后合入 |
| 2 | 自测用例及测试代码 | 1. 清晰列出测试范围（涉及的门禁场景、仓库或环境，按任务书要求必含项为准）；2. 测试代码仓需附 README 说明测试步骤，保证验收人可复现 |
| 3 | 自测报告 | 包含测试范围、执行环境、执行时间、发现的问题及处理结论 |
| 4 | 待验收代码地址 | 1. 个人代码仓链接与分支；需在个人仓邀请账号 **Ascend-CANN** 作为开发者；2. 按目标仓库规范提供 README |
| 5 | PR 申请合入 | 测试通过后，向 [cann/infrastructure](https://gitcode.com/cann/infrastructure)（或任务书指定仓库）提交 PR，CI 门禁全绿 |

## 六、提交规范

- **代码**：PR 形式提交至任务书指定仓库与目录；提交信息遵循 `type(scope): 描述` 约定（如 `feat(ci): ...`、`docs: ...`）；
- **质量门禁**：PR 必须通过目标仓库全部门禁（CodeCheck / 静态检查 / precommit 等）；
- **文档**：中英文同步（涉及对外文档时）；示例代码须可直接复现；
- **兼容性**：工具类交付需同时支持本地运行与门禁接入（按任务书要求）。

## 七、验收流程

1. 交付件齐备后，在社区任务 IT 系统提交验收申请；
2. 基础设施团队按任务书验收标准逐项核验（含交付件完整性、自测报告真实性、PR 门禁状态）；
3. 验收通过后合入 PR，任务关闭；验收意见回写任务 issue。

## 八、环境获取

开源仓提供 **100 小时免费时长**（CANNLab 云开发环境），不使用时请及时关闭；时长耗尽前请务必保存相关资料，建议及时提交备份。环境使用问题见 [CANNLab 用户手册](../CANNLab/V2/CANNLab用户手册.md)。

## 九、注意事项

1. 所有交付件需提前完成自验证，确认符合验收标准后再提交验收申请；
2. 开发前请通读本文档与任务 issue 全文；有疑问在任务 issue 评论区提问；
3. 禁止在交付物中携带任何敏感信息（密钥、内部地址等），CI 将自动拦截；
4. 基础设施交付物默认遵循本仓 LICENSE（Apache-2.0）与版权头规范。

## 十、联系方式

- **Issue 反馈**：https://gitcode.com/cann/infrastructure/issues
- **社区例会**：https://meeting.osinfra.cn/cann
- **服务支撑矩阵**：[services.md](../services.md)
- **社区邮箱**：cann@cann.team
