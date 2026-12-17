---
title: Define a CommVault Backup job
sidebar_label: Task definition
description: "Define a CommVault Backup job in OpCon to start a CommVault backup, follow it to the end, and judge its result by exit code."
tags:
  - Procedural
  - Automation Engineer
  - Jobs
  - Agents
---

# Define a CommVault Backup job

**Theme:** Configure  
**Who Is It For?** Automation Engineer

## What is it?

A CommVault Backup job tells OpCon which CommVault data to back up and how. When OpCon runs the job, the connector sends the backup request to CommVault, follows the CommVault job until it ends, and reports the CommVault job status as the exit code.

- Use this procedure when you need to schedule a CommVault backup through OpCon
- Use this procedure when later jobs must wait for, or depend on the result of, a CommVault backup

The ACS CommVault Connector supports the following task type:

| Task type | Description |
|---|---|
| Backup | Starts a CommVault backup job from an XML template and follows it until it ends |

## Global properties

The **Xml Template** and **Backup Type** lists of a Backup job show the values of two OpCon global properties. The connector reads them through the **OpCon URL** and **OpCon Token** of the agent when the job definition is opened.

| Global property | Value | When the property is not defined |
|---|---|---|
| `CV_BACKUP_FILE_NAMES` | A comma-separated list of the XML template file names in the `xmlbackupdefinitions` folder, for example `file_system.xml,script_incr.xml` | |
| `CV_BACKUP_TYPES` | A comma-separated list of the backup types to offer, for example `INCREMENTAL,FULL`. The selected value is set as the backup level of the request | The list shows `INCREMENTAL` and `FULL` |

Double quotes around an item are removed, and an item that repeats an earlier one (ignoring case) is listed once.

To add or change an XML template, see [Add XML backup templates](./installation.md#add-xml-backup-templates).

## Define a Backup job

**Prerequisite:** The CommVault agent must be defined and communicating before a Backup job can run. See [Define the ACS CommVault Connector agent](./agent-definition.md).

To define a CommVault Backup job, complete the following steps:

1. In Solution Manager, select **Library**.
2. From the **Administration** menu, select **Master Jobs**.
3. Select **+Add**.
4. In the **Schedule** field, select the schedule name from the list.
5. In the **Name** field, enter a unique name for the job within the schedule.
6. In the **Job Type** field, select **CommVault** from the list.
7. In the **Task Type** field, select **Backup** from the list.
8. Select the **Task Details** button.
9. In the **Integration Selection** section, select the CommVault agent previously defined.
10. In the **Task Configuration** section, complete the following fields:

    | Field | Description | Required |
    |---|---|---|
    | **Client Name** | The name of the computer on which the required CommVault agent is installed | Yes |
    | **Sub Client Name** | The CommVault subclient: a logical container that identifies the production data to protect | Yes |
    | **Instance** | The name of a CommVault agent instance associated with the job | Yes |
    | **Backup Set Name** | The name of a CommVault backup set | Yes |
    | **Xml Template** | The XML template that holds the backup request. The list shows the values of `CV_BACKUP_FILE_NAMES` | Yes |
    | **Backup Type** | The backup type to run. The list shows the values of `CV_BACKUP_TYPES` | Yes |
    | **Exit Code Failure Criteria** | The rules that decide, from the exit code, whether the job fails or finishes OK. See [Failure criteria](#failure-criteria) | Yes |

11. Select the **Save** button. The job is added to the schedule.

If one of the six task fields is empty when the job runs, the job fails at once with the status description `CommVault task failed to start: <field> is required.`

## Failure criteria

The exit code of a Backup job is the number of the CommVault job status. The **Exit Code Failure Criteria** compare it with one or more values and set the result to **Fail** or **Finish OK**. By default, the job fails when the exit code is not `0`, so only **Completed** finishes OK. To also accept a backup that completed with warnings, add a rule that sets exit code `1` to **Finish OK**.

A job that is killed in OpCon, or that CommVault reports as **Killed**, ends with a status of **Canceled**, whatever the criteria.

## Exit codes

The connector follows the CommVault job until it reaches one of the end states below, then reports its number as the exit code.

| Exit code | CommVault status | When |
|---|---|---|
| `0` | Completed | The backup completed |
| `1` | Completed w/ one or more warnings | The backup completed with warnings |
| `2` | Completed w/ one or more errors | The backup completed with errors |
| `3` | Failed | The backup failed in CommVault, or the connector met an unexpected error, such as a status it does not recognize |
| `4` | Failed to Start | The connector could not start the backup: the sign-in to CommVault failed, the XML template is missing or outside the `xmlbackupdefinitions` folder, or CommVault refused the request |
| `17` | Killed | The backup was killed in CommVault. The job ends with a status of **Canceled** |
| `18` | Web Server Error | The connector lost contact with the CommVault Web Console. A failed status check is retried up to 3 times in a row before the job ends with this code |

While the backup runs, OpCon shows the latest CommVault state as the job status description. The states are **Running**, **Waiting**, **Pending**, **Suspend**, **Suspended**, **Kill Pending**, **Interrupt Pending**, **Interrupted**, **Queued**, **Abnormal Termination** and **Committed**. CommVault's **Running (cannot be verified)** state is shown as **Running**.

## Killing a job

:::caution
Killing a Backup job in OpCon stops OpCon from following the CommVault job, and the OpCon job ends with a status of **Canceled**. The CommVault backup keeps running. To stop the backup, stop the job in CommVault.
:::

## Job log

Each run writes a job log, `CommVault-<id>.log`, to the `jobOutput\CommVault` folder of the connector directory. The job log contains:

- A **Job Information** block with the **Client Name**, **Sub Client Name**, **Instance**, **Backup Set Name**, **Xml Template** and **Backup type** of the job
- The connector's messages: the sign-in to CommVault, the backup request and the CommVault job ID, each status check, and the sign-out
- A line `Backup Running` each time OpCon checks the status of the running job
- A **Job Summary** block from CommVault for a job that ended in CommVault, including the job ID, job type, status, start and elapsed time, the total number of files, failed files and failed folders, the percentage complete, the subclient, and the backup level
- The result, as `Backup - Completed with <exit code> - <CommVault status>`
- A line that reports how many old job logs were deleted under **Retain Log Files**

With **Debug Mode** selected in the agent, the job log also contains `DEBUG :` lines with the requests sent to CommVault and its responses.

## Status messages

| Status description | Meaning |
|---|---|
| `Started` | The connector accepted the job and is starting the backup |
| A CommVault state, such as `Waiting` or `Running` | The backup is in progress in CommVault |
| A CommVault end state, such as `Completed` | The backup ended. See [Exit codes](#exit-codes) |
| `CommVault task failed to start: <reason>` | The job could not start, for example because a required field is empty |
| `No CommVault job is running for this task` | The connector has no record of a CommVault job for this OpCon job, for example after the service that hosts the connector restarted while the job ran. Check the job in CommVault |
| `Killed` | The job was killed in OpCon, or CommVault reported the backup as killed |

## FAQs

**Why is the Xml Template list empty?**  
The list shows the values of the `CV_BACKUP_FILE_NAMES` global property. Check that the property is defined, and that the **OpCon URL** and **OpCon Token** of the agent are set.

## Related topics

- [ACS CommVault Connector overview](./overview.md)
- [Install the ACS CommVault Connector](./installation.md)
- [Define the ACS CommVault Connector agent](./agent-definition.md)
