# Markdown文档门禁部署指导

> [!NOTE]说明：
>
> 当前文档门禁检查功能正在持续更新和完善中，欢迎开发者反馈问题和意见。

## 概述

为保障开源文档的基础质量，社区为CANN组织下的开源项目统一引入了文档自动化检视工具，即`StaticCheck_md_check`文档门禁，用于排查文档中的低错问题。

本文档面向所有参与CANN开源贡献的生态开发者，介绍文档门禁的工作机制、检查项、部署方法、提交前本地自检、检查结果查看与误报处理方式。

开始贡献前，请开发者先阅读《[CANN文档写作规范](https://gitcode.com/cann/community/blob/master/contributor/docs/document_writing_specs.md)》了解社区文档规范。

## 工作机制

开发者向开源项目提交Pull Request（PR）时自动触发工程门禁；若PR涉及*.md文件变更，将自动执行`StaticCheck_md_check`文档门禁，针对Markdown的变更内容（diff）进行基础质量检测。

**通过门禁检查是PR合入的必要条件之一**：门禁不通过时，`compile`编译无法正常通过，PR无法正常合入。当门禁返回如下结果时，表示已通过文档门禁检视。

![md-check-ci](figures/md-check-ci.png)

## 检查项一览

`StaticCheck_md_check`门禁目前包含如下检查项。

|检查项|功能说明|拦截策略|
|-----|-----|-----|
|[StaticCheck_markdownlint](#staticcheck_markdownlint)|Markdown基础语法检查|Error报错，直接拦截|
|[StaticCheck_tag_closed](#staticcheck_tag_closed)|HTML标签闭合检查|Error报错，直接拦截|
|[StaticCheck_link_validity](#staticcheck_link_validity)|链接可访问性检查|Error报错，直接拦截|
|[StaticCheck_resource_existence](#staticcheck_resource_existence)|资源有效性检查|Error报错，直接拦截|
|[StaticCheck_codespell](#staticcheck_codespell)|英文单词拼写检查|Warning提示，不拦截|
|[StaticCheck_compliance](#staticcheck_compliance)|编码格式、产品标签等合规性检查|Error报错，直接拦截|

拦截策略分为两类：问题以Warning告警呈现时，提示修改但不拦截合入；问题以Error错误呈现时，直接拦截合入，须修复后重新提交。

各检查项的详细说明与正反例，请参见[检查项介绍](#检查项介绍)章节。

## 门禁部署

**新建开源项目仓时，请同步部署`StaticCheck_md_check`门禁**，使文档质量看护与项目演进同步启动，存量仓库也可按同样方式申请部署。

- **申请方式**：请提交issue至[cann/infrastructure](https://gitcode.com/cann/infrastructure)基础设施仓，说明申请配置的开源项目、期望看护的md范围（默认看护项目全部md）或需要屏蔽看护的md目录/指定文件。
- **拦截说明**：CANN组织下所有开源项目的门禁拦截策略保持一致，由基础设施团队统一管理，暂不支持自定义拦截策略。

部署后，任何修改*.md文件的PR均须通过文档门禁检视，否则PR无法正常合入。

## 问题定位与处理

### 查看门禁结果

门禁检查不通过时，可通过如下方式查看检查结果：

- **方法1（推荐）**：通过流水任务表格下方的“失败详情”查看具体描述，更详细的检查结果请下载`StaticCheck.csv`文件，文件内容示例如下：

  |检查类型|检测结果|是否拦截|严重程度|文件路径|错误位置|错误信息|错误内容|
  |---|---|---|---|---|---|---|---|
  |StaticCheck_markdownlint|通过|-|-|-|-|-|-|
  |StaticCheck_resource_existence|通过|-|-|-|-|-|-|
  |StaticCheck_codespell|通过|-|-|-|-|-|-|
  |StaticCheck_compliance|通过|-|-|-|-|-|-|
  |StaticCheck_link_validity|不通过|拦截|严重|SECURITY.md|第10行|锚点无法访问|#A-文件（夹）各场景权限管控推荐最大值|
  |StaticCheck_tag_closed|不通过|拦截|严重|npugraph_ex.md|第42行|HTML标签匹配失败|\</br>|

- **方法2**：通过项目`Actions`菜单获取：进入“PR-pipeline_${开源项目}”的“CodeCheck_staticcheck_md_check”任务，点击`任务结果 > upload`下载检测结果文件`StaticCheck.csv`。

  ![md-check-action-1](figures/md-check-action-1.png)

  ![md-check-action-2](figures/md-check-action-2.png)

获取检查结果后，开发者需根据csv文件里错误位置（md行号）、错误信息（问题原因）、错误内容（原文描述）等信息进行定位和分析。问题修复后可以先[提前本地自检](#提前本地自检)，本地验证通过后再重新提交PR，直至门禁通过。

### 提前本地自检

为提高PR门禁通过率，建议开发者在提交PR前先在本地开发环境完成文档质量检查。

在VS Code插件市场搜索`CANNBot Toolkit`扩展项并安装，启用插件的“文档质检”功能，支持门禁模式、全量模式与自定义模式，推荐门禁模式检查。具体操作如下：

1. 选择文档检查模式，推荐“门禁模式”（已覆盖PR门禁检查项）。

    ![cannbot-md-check1](figures/cannbot-md-check1.png)

2. 选择目标md文件，右键选择`CANNBot` > `文档质检` > `开始质检`。

    ![cannbot-md-check2](figures/cannbot-md-check2.png)

3. 点击页面生成的质检报告可以查看检查结果，结果字段与前文`StaticCheck.csv`类似。

关于CANNBot插件安装和详细使用教程请参见《[CANNBot用户指南](../../CANNBot/CANNBot-User-Guide.md)》。

### 误报处理

若确认门禁检查结果属于误报，请提交issue至[cann/infrastructure](https://gitcode.com/cann/infrastructure)基础设施仓，说明误报PR链接与问题的详细描述，便于工程人员快速定位和分析。特殊单词（如专有名词、缩写）需加入拼写检查忽略清单的，也可通过该方式反馈。

## 检查项介绍

### StaticCheck_markdownlint

针对Markdown文档进行语法与格式的基础检查，具体规则介绍与正反例请参考[markdownlint规则说明](https://github.com/DavidAnson/markdownlint/blob/main/README.md)。

### StaticCheck_tag_closed

检查文档中HTML标签是否成对闭合。请注意，代码块内的HTML标签不会被扫描。

- 反例：

    ```text
    <table>
      <tr>
        <th>Header 1
        <th>Header 2</th>   <!-- 错误1：未闭合的<th> -->
      <tr>                  <!-- 错误2：未闭合的<tr> -->
        <td>Data 1<td>      <!-- 错误3：未闭合<td> -->
        <td>Data 2</td>
    </table>                <!-- 错误4：未闭合的<tr>导致结构错乱 -->
    ```

- 正例：

    ```text
    <table>
      <tr>
        <th>Header 1</th>
        <th>Header 2</th>
      </tr>
      <tr>
        <td>Data 1</td>
        <td>Data 2</td>
      </tr>
    </table>
    ```

### StaticCheck_link_validity

检查文档中出现的所有链接是否可访问。

- 反例：

    ```text
    [仓库介绍](https://gitcode.com/cann/ops-math/master/README.md)  <!-- 链接缺少blob路径，导致404 -->
    ```

- 正例：

    ```text
    [仓库介绍](https://gitcode.com/cann/ops-math/blob/master/README.md)
    ```

### StaticCheck_resource_existence

检查文档引用的本地资源（如图片、链接文件）是否存在。

- 反例：

    ```text
    ![ci图片](./ci_result.jpg)  <!-- 图片相对路径错误 -->
    ```

- 正例：

    ```text
    ![ci图片](./figures/ci_result.jpg)
    ```

### StaticCheck_codespell

检查文档中英文单词拼写错误，详细信息可参考[codespell开源项目](https://github.com/codespell-project/codespell)。若专有名词、缩写等被误判为拼写错误，可参见[误报处理](#误报处理)申请加入忽略清单。

### StaticCheck_compliance

主要进行如下检查：

- 检查md文件的**编码格式**是否为UTF-8（无BOM）：其他编码格式以及UTF-8 with BOM等带BOM的变体均会导致检查不通过。

  > [!NOTE]说明：
  >
  > md文档可能用于昇腾官网、GitCode、VS Code等多平台呈现，而各平台渲染能力存在差异，因此需对md编码格式作统一要求。

- 检查文档中的**产品标签**是否规范：产品标签以注释对形式呈现，主要用于实现文档内容按产品类型过滤发布。

    ```text
    <!-- npu="910" id1 -->
    Atlas训练系列产品：参数x暂不支持DT_FP16、DT_BF16、DT_FP32数据类型。
    <!-- end id1 -->
    ```

  目前仅要求产品文档打标签，产品标签的详细要求和规则，请参见《[CANN文档写作规范](https://gitcode.com/cann/community/blob/master/contributor/docs/document_writing_specs.md)》的“产品标签使用规范”章节。
