## 4.1 Overview and Positioning

AI Workbench is the AI development workbench in CANNLab. In a connected CANNLab environment, you can hand a task to an Agent in natural language, and the Agent reads code, modifies code, runs commands, and shows you the file changes.

![AI Workbench homepage](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/40_ai_workbench_overview.png)

**Relationship to the CANNLab Environment**

AI Workbench works directly with the CANNLab environment and its directories. Before you start, create an environment in CANNLab and keep it running. In AI Workbench, select a CANNLab directory as your project; the Agent reads, writes, and runs commands within that project directory.

**What You Can Do**

| Capability | Description |
|:---|:---|
| Read code | Have the Agent read code and files in the project |
| Modify code | Describe the change you need and have the Agent modify the corresponding files |
| Run commands | Have the Agent run commands in the environment |
| View file changes | See which files the Agent changed and what changed |

You can also choose different Agents and use skills and workflows to complete specific tasks.

**Interface**

The session view has three columns. The task input box is at the bottom of the center column.

![AI Workbench session view with projects and sessions on the left, the conversation and task input box in the center, and files on the right](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/47_ai_workbench_interface.png)

| Area | Content |
|:---|:---|
| Left | **New Session**, **Skills**, **Scheduled Tasks**; project and session lists; **Settings** |
| Center | Conversation area showing tasks and the Agent's execution process; task input box at the bottom |
| Right | **Files**, **Changes**, and **Preview** tabs for browsing project files and viewing changes |

The left sidebar groups sessions by project, and a project can contain multiple sessions.

**Basic Concepts**

| Concept | Description |
|:---|:---|
| Project | A CANNLab directory selected in AI Workbench; the Agent reads, writes, and runs commands within that project directory |
| Session | A continuous conversation that contains messages, the execution process, and file changes |
| Agent | The AI assistant that performs tasks; you can select one above the input box |
| Skill | A reusable capability package that lets an Agent complete a type of task in a specific way |
| Workflow | A preset process that connects multiple steps or multiple Agents |
| Subagent | An executor created by the main Agent for a subtask; its results are shown in the conversation |

## 4.2 Prerequisites and Access

AI Workbench is currently available on a whitelist basis, and there is no external self-service application channel yet. Before you start, make sure the following conditions are met:

| Condition | Description |
|:---|:---|
| AtomGit account | Signed in |
| Whitelist | Your AtomGit username is on the whitelist |
| CANNLab environment | Created and **Running** |
| Workbench service | Installed and started in the environment terminal |

**Steps**

1. Sign in to your AtomGit account and confirm that your username is on the whitelist.
2. Go to **Your Environments** in CANNLab, create an environment, and wait for its status to become **Running**.

   When it is ready, the environment is shown as **Running** in the **Your Environments** list.

   ![Your Environments in CANNLab and the AI Workbench entry in the left navigation](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/41_ai_workbench_env_running.png)

3. Connect to the environment and open a terminal, then run the following command to install and start the AI Workbench service:

   ```bash
   npm install -g cannbot-core && cannbot-core serve
   ```

4. When the command finishes, the terminal indicates that the service has started in the background.

   ![Starting the AI Workbench service in the terminal](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/42_ai_workbench_start_service.png)

## 4.3 Quick Start

This section walks you through a real task, from entering AI Workbench to seeing the first result. Before you start, make sure the prerequisites in 4.2 are met.

1. In the CANNLab left navigation, click **AI Workbench**.

   ![AI Workbench entry in the CANNLab left navigation](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/66_ai_workbench_entry.png)

2. At the bottom of the homepage, click **Select Environment** and choose an environment that is **Started**.

   If no environment is started, start one in CANNLab first, then return here.

   ![Select a started environment](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/43_ai_workbench_connect_env.png)

3. Click **Select Project** and choose a directory as your project.

   After you select it, the project name is shown at the bottom.

   ![Select a directory as the project](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/44_ai_workbench_select_project.png)

4. Select an Agent above the input box. This section uses **Claude Code** as an example.

5. Describe your task in the input box. You can copy the following example prompt.

   > Briefly introduce this project and generate a summary.

   Click the send button in the lower-right corner of the input box. The session opens and the Agent starts working.

   ![Enter a task and send it](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/45_ai_workbench_first_task.png)

6. Review the progress and results in the conversation. In this example, the Agent described the project’s purpose and directory structure and created a summary file named `PROJECT_SUMMARY.md`. Click **Changes** on the right and select the file to review the added content.

   ![View the task result and file changes](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/46_ai_workbench_task_result.png)

> **Note**
> Entering a task in the homepage input box starts a new session directly. In a session, click **New Session** on the left to return to the homepage input box.

## 4.4 Chatting with an Agent

**Select an Agent**

Select an Agent above the input box. The selected Agent is highlighted. This section uses **Claude Code** as an example.

**Send a Task**

1. Describe your task in natural language in the input box.
2. Click the send button at the lower-right corner of the input box.

The page switches to the session view and the Agent starts working.

![Select Claude Code and enter a task](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/45_ai_workbench_first_task.png)

**View the Execution Process**

While the Agent works, it lists its thinking process and execution steps in the conversation, such as running commands and reading files.

- Click **Thinking Process** or the arrow to the right of an execution step to expand or collapse the details.
- While the task is running, a stop button is shown at the lower-right corner of the input box. Click it to stop the task.

![Execution process and stop button while a task is running](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/48_ai_workbench_execution_running.png)

**Subagents**

The main Agent can create subagents to handle subtasks. When it does, the interface is split into **Main Agent** and **Subagent** panels, and the subagent's task and results are shown in the **Subagent** panel.

![Main Agent and Subagent panels](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/49_ai_workbench_subagent_message.png)

## 4.5 Using Skills and Workflows

**Install a Skill**

1. In the left navigation, click **Skills**.

   ![Skill list](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/50_ai_workbench_skill_list.png)

2. Find the skill you need and click the plus icon at the upper-right corner of its card. You can also open the skill details and click **Install Skill**.

   ![Click the plus icon at the upper-right corner of a skill card to install it](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/54_ai_workbench_skill_install.png)

3. After installation, the skill appears in **My Skills**.

**Upload a Skill**

1. At the upper-right corner of the **Skills** page, click **Add Skill**.
2. In the **Upload Skill** window, choose an upload method:
   - **Local Upload**: Drag in or select a skill package, click **Next**, and follow the prompts to complete file preview and basic information.
   - **Import from Repository**: Enter the URL of a public AtomGit repository. The import dialog refers to AtomGit as GitCode. Click **Read Repository**, then follow the prompts to preview the files and enter the basic information.

   ![Upload a skill package locally](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/55_ai_workbench_skill_upload_local.png)

   ![Import a skill from a public AtomGit repository](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/56_ai_workbench_skill_upload_repo.png)

3. After upload, the skill appears in **My Skills** and can be used immediately. After it is submitted for review and approved, other users can also use it.

> **Note**
> New skills are uploaded as private first and become public only after review and approval.

**Use a Skill**

In **My Skills**, find an installed skill and click the circled plus icon on its card (Use in Conversation). You can also open the skill details and click **Use in Conversation**.

![Installed skill details with the Use in Conversation button](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/57_ai_workbench_skill_detail.png)

The page returns to the homepage, and the skill is selected in the input box.

![Skill selected in the input box](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/51_ai_workbench_skill_selected.png)

**Use a Workflow**

1. On the homepage, click a workflow card to open **Workflow Details**.
2. Review the Agents and Skills in the workflow, then click **Use Workflow in Conversation**.

   The workflow is selected in the input box.

   ![Workflow details](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/52_ai_workbench_workflow_detail.png)

3. Enter a task and send it; the workflow starts running. The workflow name is shown at the top of the session, and the execution steps are shown in the conversation.

   ![Workflow running](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/53_ai_workbench_workflow_running.png)

**Select in the Conversation**

In addition to selecting from the Skills page and Workflow Details, you can type `/` in the input box and select a skill or workflow from the list. After selection, the skill or workflow is shown in the input box; enter a task and send it.

## 4.6 Viewing Files and Changes

On the right side of a session, use the **Files**, **Changes**, and **Preview** tabs to view project files and the Agent's changes.

**View Files**

1. Click the **Files** tab on the right.
2. Expand directories in the file tree and click a file.
3. View the file contents directly in the **Files** tab. Click the zoom icon in the upper-right corner to enlarge the view, or click **File List** to return to the file tree.

Type a file name in **Search by File Name** to locate a file quickly. If the file list is not up to date, click **Refresh** at the upper-right corner.

![File tree on the right](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/58_ai_workbench_file_tree.png)

![Contents of CHANGELOG.md in the Files tab](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/59_ai_workbench_file_preview.png)

**Preview HTML and Images**

The **Preview** tab supports only HTML files and images. Open one of these files in the **Files** tab and click the preview button to switch to **Preview**. You can read plain text and code directly in **Files**. See Section 4.8 for file size limits.

**View Changes**

1. Click the **Changes** tab on the right.
2. The **Changes** tab first lists the changed files in the current Git workspace. Select a file.
3. The line-level comparison is shown on the right: green for additions, red for deletions, with the number of added and deleted lines at the top. Click the zoom icon at the upper-right corner to enlarge the view.

Click **Change List** at the top to return to the list of changed files.

![Change comparison](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/60_ai_workbench_file_diff.png)

## 4.7 Session and Project Management

**Manage Sessions**

In the session list on the left, click **...** to the right of a session to open the actions menu.

| Action | Description |
|:---|:---|
| **Pin** | Move the session to the **Pinned** group on the left; after pinning, **Pin** changes to **Unpin** |
| **Rename** | Change the session name |
| **Mark as Unread** | Mark the session as unread |
| **Archive** | Archive the session; archived sessions are no longer shown in the current session list |
| **Delete** | Delete the session |

![Session actions menu](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/61_ai_workbench_session_menu.png)

After you pin a session, it appears in the **Pinned** group on the left.

![Pinned session and Unpin menu](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/63_ai_workbench_session_state.png)

**View Archived Conversations**

Archived sessions are not shown in the current session list. At the bottom of the left navigation, click **Settings**, then open **Archived Conversations** to view archived sessions.

![Archived conversations list](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/64_ai_workbench_archived_sessions.png)

In the archived conversations list, you can **Restore** or **Delete** a session.

**Project Information**

In the project list on the left, click **...** to the right of a project name to view the project name, number of sessions, and directory path.

Click the arrow to the right of a project to expand or collapse its sessions.

![Project information](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/62_ai_workbench_project_menu.png)

## 4.8 Constraints and Limitations

AI Workbench automatically selects a resource limit tier based on the specifications of the selected CANNLab environment. No manual configuration is required.

**Tiers and Environment Specifications**

| Tier | Applicable environment specifications |
|:---|:---|
| s | CPU 16vCPUs/32GiB; NPU A2 1 card 16vCPUs/32GiB |
| m | CPU 32vCPUs/64GiB; NPU A2 1 card 32vCPUs/32GiB |
| l | NPU A3 1 card 40vCPUs/240GiB |
| xl | NPU A2 8 cards 192vCPUs/1536GiB; NPU A3 8 cards 320vCPUs/1920GiB |

Other specifications are matched automatically by vCPU and memory; specifications below the m tier thresholds use tier s.

**Tiered Concurrency Limits**

| Item | s | m | l | xl |
|:---|:---|:---|:---|:---|
| Concurrent live sessions | 6 | 8 | 12 | 20 |
| Concurrent top-level conversations | 3 | 4 | 6 | 8 |
| Subagents per parent Agent | 4 | 4 | 6 | 8 |
| Concurrent subagents globally | 4 | 6 | 8 | 12 |
| Subagent depth | 2 | 2 | 2 | 2 |
| Concurrent file uploads | 2 | 2 | 4 | 4 |

Concurrent live sessions include idle sessions and subagents. When the number of concurrent top-level conversations exceeds the limit, new tasks show an environment busy message.

**Common Limits**

| Item | Limit | Description |
|:---|:---|:---|
| Data directory quota | 30 GB per environment | Includes 10 GB for uploads, 10 GB for skills, and 500 MB for logs |
| Single file upload | 8 MB | |
| Viewing file contents | Text and code 2 MB, images 8 MB, other binary files 4 MB | The browser does not display the contents of a file that exceeds the limit for its type. |
| **Preview** tab | HTML files and images only | Click the preview button in the **Files** tab. See Section 4.6 for details. |
| Free disk space | Below 10 GB | New uploads, skill installations, and large file writes are rejected |
| Idle session reclamation | 5 minutes | Subagents are reclaimed immediately after completion |
| Whitelist | Granted by AtomGit username | No external self-service application channel yet |

Multiple tabs in the same environment share the concurrency quotas above.

> **Note**
> Upload, skill, and log quotas are included in the data directory quota, not additional allocations. The limits above are defaults for the current version and may change.

## 4.9 FAQ

### Q1: "Environment connection failed" and the Workbench service is not responding

**【Symptom】**
When you open AI Workbench or submit a task, the page shows **Environment Connection Failed** and the message "cannbot-core is not responding. Please run the following in the environment terminal:".

![Environment connection failure prompt](https://raw.gitcode.com/cann/infrastructure/raw/master/docs/CANNLab/V2/images/65_ai_workbench_connection_failed.png)

**【Root Cause】**
The AI Workbench service is not installed or started in the CANNLab environment.

**【Troubleshooting】**

1. Open a terminal in that environment.
2. Run the following command to install and start the AI Workbench service:

   ```bash
   npm install -g cannbot-core && cannbot-core serve
   ```

3. Return to AI Workbench and select the environment again.
