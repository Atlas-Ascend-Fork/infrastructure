****
##  🚀 CANN社区Bot用户交互流程

CANN社区中所有项目均由Bot维护，这意味着开发人员可以在每个Pull Request或者Issue下面可以通过评论触发Bot命令， 主要交互流程图如下：

![alt text](images/robot.png)

## 🎯 如需了解详细的命令，可参考下方详细表格

| 命令 | 示例 | 使用范围 | 描述 | 面向对象 | 使用仓库 |
|--|--|--|--|--|--|
| /check-cla | 	/check-cla | Pull Request | 强制重新检查Pull Request的CLA状态。如果Pull Request的提交者已经签署了CLA协议，则cann-cla/yes标签将会被添加到Pull Request中；如果没有，则标签cann-cla/no将被添加到Pull Request中。 | 所有开发者 | 所有仓库 |
| /cla cancel | /cla cancel | Pull Request | 强制删除cann-cla/yes标签。 | 仓库所属SIG的maintainer/committer | 所有仓库 |
| /compile | /compile | Pull Request | 触发 CI 门禁流水线（含静态检查、编译构建、测试等）。执行通过后，该Pull Request会被打上ci-pipeline-passed的标签。若执行失败，该Pull Request会被打上ci-pipeline-failed的标签。 | 所有开发者 | 所有仓库 |
| /lgtm | /lgtm | Pull Request | 添加用于代表代码已经评审过的标签 lgtm。 | 仓库所属SIG的maintainer/committer/reviewer（及仓库/分支/目录配置成员） | 所有仓库 |
| /lgtm cancel | /lgtm cancel | Pull Request | 移除用于代表代码已经评审过的标签 lgtm。 | 仓库所属SIG的maintainer/committer/reviewer（及仓库/分支/目录配置成员） | 所有仓库 |
| /approve | /approve | Pull Request | 添加用于代表maintainer或committer同意合并的标签 approved，默认采取squash合并方式（仓库/分支另有配置时以配置为准）。 | 仓库所属SIG的maintainer/committer（命中受控目录或统一权限配置时以对应名单为准）；组织级治理PR按对应治理文档执行 | 所有仓库 |
| /approve cancel | /approve cancel | Pull Request | 移除用于代表maintainer或committer同意合并的标签 approved。 | 仓库所属SIG的maintainer/committer（命中受控目录或统一权限配置时以对应名单为准）；组织级治理PR按对应治理文档执行 | 所有仓库 |
| /check-pr | /check-pr | Pull Request | 检查Pull Request中的标签是否满足条件，如果满足条件，则合并Pull Request。 | 任何人都可以在Pull Request上触发此命令 | 所有仓库 |
| /merge-method merge\|squash\|rebase\|cancel | /merge-method merge <br> /merge-method squash <br> /merge-method rebase <br> /merge-method cancel | Pull Request | 由仓库Maintainer为单个Pull Request选择合并方式：merge（普通合并，保留原始提交历史）、squash（压缩为单个提交）、rebase（变基合并）、cancel（移除全部合并方式标签，恢复默认合并方式）。未使用该命令时，Pull Request默认采用squash合并方式；若仓库单独配置了默认合并方式，则以仓库配置的默认合并方式为准。该命令不会绕过任何审批/CI/CLA门禁。 | 仓库所属SIG组的maintainer | 所有仓库 |
| /merge | /merge | Pull Request | 添加用于代表branch_keeper同意合并的标签 keeper_approved。 | 仓库对应分支的branch_keeper | 所有仓库 |
| /reject | /reject | Pull Request | 阻止该Pull Request合入。仓库所属SIG组的committer/reviewer（或仓库级entry committer/reviewer）评论/reject后，机器人会阻止该PR合入，并评论列出发起/reject的成员，提示与其沟通确认问题是否已解决，同时要求这些成员在确认后追加/lgtm或/approve以解除阻止（无需其他命令）。 | 仓库所属SIG组的committer/reviewer或仓库级entry committer/reviewer | 所有仓库 |
| /kind ** | /kind bug, **可接受大小写字母、数字、中划线、下划线，对于下面的规则通用** | Pull Request <br> Issue | 添加标签 kind/bug。 | 仓库所属SIG的maintainer/committer可以直接添加；其他人可以使用评论添加标签，如kind/bug，前提是仓库中必须存在此标签，否则添加不上 | 所有仓库 |
| /remove-kind ** | /remove-kind bug | Pull Request <br> Issue | 移除标签 kind/bug。 | 所有人 | 所有仓库 |
| /priority ** | /priority high | Pull Request <br> Issue | 添加标签 priority/high。 | 仓库所属SIG的maintainer/committer可以直接添加；其他人可以使用评论添加标签，如priority/high，前提是仓库中必须存在此标签，否则添加不上 | 所有仓库 |
| /remove-priority ** | /remove-priority high | Pull Request <br> Issue | 移除标签 priority/high。 | 所有人 | 所有仓库 |
| /sig ** | /sig AI | Pull Request <br> Issue | 添加标签 sig/AI。 | 仓库所属SIG的maintainer/committer可以直接添加；其他人可以使用评论添加标签，如sig/AI，前提是仓库中必须存在此标签，否则添加不上 | 所有仓库 |
| /remove-sig ** | /remove-sig AI | Pull Request <br> Issue | 移除标签 sig/AI。 | 所有人 | 所有仓库 |
| /good ** | /good first-issue | Pull Request <br> Issue | 添加标签 good/first-issue。 | 仓库所属SIG的maintainer/committer可以直接添加；其他人可以使用评论添加标签，如good/first-issue，前提是仓库中必须存在此标签，否则添加不上 | 所有仓库 |
| /remove-good ** | /remove-good first-issue | Pull Request <br> Issue | 移除标签 good/first-issue。 | 所有人 | 所有仓库 |
| /assign [[@]...] | /assign <br> /assign @cann-robot | Issue | 为Issue指派一位负责人。 | 所有人 | 所有仓库 |
| /unassign [[@]...] | /unassign <br> /unassign @cann-robot | Issue | 取消Issue指派的负责人。 | 所有人 | 所有仓库 |
| /label add ** | /label add bug <br> 支持一次添加多个标签，标签名之间用空格分隔，比如/label add bug resolved | Issue | 添加仓库中已存在的指定标签（任何角色均不可通过此命令添加仓库中不存在的标签）。 | 所有人（受控标签除外，如 `Accepted` 仅限 maintainer） | 所有仓库 |
| /label remove ** | /label remove bug <br> 支持一次删除多个标签，标签名之间用空格分隔，比如/label remove bug resolved | Issue | 删除指定的标签。 | 所有人（受控标签除外，如 `Accepted` 仅限 maintainer） | 所有仓库 |
| /close | /close | Pull Request <br> Issue | 关闭当前 Issue（需满足关联PR均已合入或关闭）或 Pull Request。 | 作者或仓库所属SIG的maintainer/committer | 所有仓库 |
| /reopen | /reopen | Issue | 重新打开已关闭的 Issue。 | 作者或仓库所属SIG的maintainer/committer | 所有仓库 |
| /check-issue | /check-issue | Pull Request | 重新检查 Pull Request 是否已关联 Issue，满足条件时移除 `needs-issue` 标签。 | 所有人 | 仅启用关联检查的仓库 |
| /remove-needs-issue | /remove-needs-issue | Pull Request | 移除 `needs-issue` 标签。 | 仓库所属SIG的maintainer/committer | 仅启用关联检查的仓库 |

> 组织级治理PR（如新建SIG、SIG成员变更、PMC/TSC成员变更）的`/approve`执行人，以[社区治理文档](https://gitcode.com/cann/community/blob/master/contributor/organization.md)中规定的`tsc_members`、`pmc_members`或对应SIG maintainers为准。

## 🔍 FAQ

#### 1. **请问签署cla协议遇到问题，需要怎么处理？**

请参考[cla使用指南](../cla/cla使用指南.md)

#### 2.  **请问PR评论/lgtm和/approve后，没有自动打上lgtm和approved标签，需要怎么处理？**
1. 首先请查看确认评论/lgtm和approve的人是否是对应模块的maintainer和committer，完整的maintainer和committer名单可以在PR的第一条评论点击对应的链接查看，如下图所示：
    
    ![alt text](images/image-12.png)

    **注意：** 需要仔细对比评论人的gitcode-id 与 `org-info.yaml`（maintainer）或 `sig-info.yaml`（committer/reviewer、受控目录）里填写的gitcode-id，并且id区分大小写；若id不一致，会导致无法打上对应的标签，请提PR修改对应文件中的id，PR合入后最长约35分钟权限生效，权限生效后，重新给PR评论/lgtm和/approve即可

2. 然后检查评论各模块/lgtm和/approve数量是否足够：CANN 默认每个模块需要 **2个 `/lgtm` 和 1个 `/approve`**（部分仓库通过仓库配置或 `.infra/robot.yaml` 另行配置了不同数量，具体以 PR 评论中的审批进度表为准）；组织级治理PR的批准人以上方社区治理文档为准；

3. 对比检查评论/lgtm和/approve的时间和PR最新的一个commit的时间，如果评论时间早于commit的时间，则评论无效，如下图所示：

    ![alt text](images/image-13.png)

    ![alt text](images/image-14.png)

    **问题原因:** 造成这个现象出现，一般是开发者提交代码使用的机器设置的时间与实际时间不一致导致的

    **推荐解决办法:** 重新设置机器的时间与实际时间保持一致，然后本地代码仓回退至上一个commit，重新提交代码并push

4. 如果以上情况都检查过确认没有问题，但还是没有打上对应的lgtm和approved标签，可能是网络波动导致的，请耐心等待1min然后重新评论/lgtm或者/approve触发打标签即可(除了PR作者和机器人，任意一人评论都可以)。

#### 3.  **请问PR具备足够标签后并没有自动合入，需要怎么处理？**

PR具备足够标签后并没有自动合入，机器人会评论相应的提示信息，主要分为以下几种情况:
1. 评论提示信息是"Do not meet the condition of Fast-forward Merge, please do the rebase."

    ![alt text](images/image-1.png)
    
    **问题原因:** 仓库PR设置的合并模式是只有满足 fast - forward 条件（指 pull request 中的 commits 都是基于目标分支最新的 commit 提交点进行提交的）下才能执行合并操作，否则会提示开发人员进行 rebase 操作。
    
    **推荐解决办法有如下两个（二选一）：**
    - PR的作者基于目标分支最新的commit rebase代码；
    - 或者联系仓库管理员修改仓库设置里的PR合并模式，如下图所示：

    ![alt text](images/image-2.png)

    **规避措施:** 仓库管理员在创建仓库时，参考上图所示设置好PR合并模式。

2. 评论提示信息是"You do not have permissions to push into target branch"

    ![alt text](images/image-3.png)
    
    **问题原因:** 机器人账号没有合入该分支PR的权限。
    
    **推荐解决办法如下：**
    联系仓库的管理员修改仓库设置，授予机器人账号合入对应分支PR的权限，如下图所示：

    ![alt text](images/image-4.png)

    **规避措施:** 仓库管理员在创建仓库时，参考上图所示授予机器人账号合入对应分支PR的权限。

3. 评论提示信息是"Failed to squash. You can try the following methods to solve the problem..."

    ![alt text](images/image-5.png)

    **问题原因:** PR的代码和目标分支的最新代码存在冲突。
    
    **推荐解决办法如下**：
    请开发者参考评论提示解决冲突后重新push代码。
    
    **规避措施:** 开发者在提交代码前先pull主仓的最新代码，在本地代码仓确认没有代码冲突后再提交代码。

4. 评论提示信息是"Something went wrong during merge: git update-ref: exit status 128..."
    
    ![alt text](images/image-6.png)
    
    **问题原因:** 同一时间、同一个仓库、同一个分支另外一笔PR正在合入，产生的并发问题。
    
    **推荐解决办法如下：**
    请开发者耐心等待1min左右，再次评论/check-pr触发PR合入，可以解决此问题。

5. 评论提示信息是"The MR can not be merged, because of this MR is work in process."
    
    **问题原因:** PR标题以[WIP]开头，PR无法被合入。
    
    **推荐解决办法如下：**
    删除PR标题上的[WIP]，如下图所示：
    
    ![alt text](images/image-7.png)

    **规避措施:** PR标题不要以[WIP]开头。

6. 评论提示信息是"The MR can not be merged, because of CodeReview discussion not resolved."
    
    **问题原因:** PR存在未解决的评审意见，PR无法被合入。
    
    **推荐解决办法如下：**
    请开发者先解决评审意见，如下图所示：

    ![alt text](images/image-8.png)

    **规避措施:** PR合入前请开发者确认PR的所有评审意见已经被解决。

7. 评论提示信息是"The following labels are not ready..."

    ![alt text](images/image-9.png)

    ![alt text](images/image-10.png)
    
    **问题原因:** 常见原因包括：① 标签缺失；② 缺少操作日志；③ 非机器人账号手动添加了受控标签；④ 标签已过期（如部分仓库 `ci-pipeline-passed` 超过 72 小时）；⑤ 标签添加时间早于 PR 最新更新（`cla` 标签除外）。
    
    **推荐解决办法如下：**
    若标签由非机器人账号手动添加、缺少操作日志或早于 PR 最新更新，先移除该标签后重新评论对应指令触发；若标签缺失或已过期，直接重新评论对应指令（如 `/compile`、`/lgtm`、`/approve`、`/check-cla`）触发即可

    ![alt text](images/image-11.png)

    **规避措施:** 请开发者不要自己添加lgtm、approved、cann-cla/yes、ci-pipeline-passed等标签
