---
title: ACS CommVault Connector overview
sidebar_label: Overview
description: "Learn how the ACS CommVault Connector starts CommVault backup jobs from OpCon, follows them to the end, and reports the result."
tags:
  - Conceptual
  - Automation Engineer
  - System Administrator
  - Agents
  - Jobs
---

# ACS CommVault Connector overview

**Theme:** Overview  
**Who Is It For?** Automation Engineer, System Administrator

## What is it?

The ACS CommVault Connector lets OpCon start CommVault backup jobs and follow them until they end. The connector talks to the CommVault Web Console API, so no CommVault software is installed on the OpCon side.

- Use this connector when you need to schedule CommVault backups from OpCon, alongside the jobs that depend on them
- Use this connector when you need the result of a CommVault backup to decide what OpCon runs next

The connector provides one job sub-type, **Backup**. Each Backup job names the CommVault client, subclient, instance and backup set to protect, the backup type to run, and an XML template that holds the rest of the backup request.

## How it works

When OpCon runs a Backup job, the following sequence occurs:

1. The connector writes the job settings to the start of the job log.
2. The connector signs in to the CommVault Web Console API with the CommVault user selected in the agent definition.
3. The connector reads the XML template selected in the job, fills in the **Client Name**, **Sub Client Name**, **Instance**, **Backup Set Name** and **Backup Type** values, and sends the request to CommVault. CommVault starts the backup job and returns its job ID.
4. The connector waits 5 seconds, then checks the status of the CommVault job every 10 seconds. While the job runs, OpCon shows the latest CommVault state (for example, **Waiting**, **Pending** or **Running**) as the job status description.
5. When the CommVault job reaches an end state, the connector writes the CommVault job summary to the job log and signs out of CommVault.
6. The connector reports the CommVault job status number as the job's exit code. The job's **Exit Code Failure Criteria** decide whether the job finishes OK or fails. By default, only exit code `0` (**Completed**) finishes OK.

For the exit codes, the failure criteria and the job log, see [Define a CommVault Backup job](./task-definition.md).

## Components

| Component | Description |
|---|---|
| ACS CommVault plugin | The connector itself. It runs within OpCon (on-premises) or the relay (OpCon Cloud) and calls the CommVault Web Console API |
| CommVault agent | The OpCon agent definition, of type **CommVault**, that holds the CommVault server address, the CommVault user, and the OpCon REST API settings |
| XML templates | Backup request files kept in the `xmlbackupdefinitions` folder of the plugin directory. Each Backup job selects one |
| Global properties | `CV_BACKUP_FILE_NAMES` and `CV_BACKUP_TYPES` list the XML templates and backup types that a Backup job can select |

## FAQs

**Does killing the job in OpCon stop the CommVault backup?**  
No. Killing the job stops OpCon from following the CommVault job, and the job ends with a status of **Canceled**. The backup keeps running in CommVault. To stop it, stop the job in CommVault.

**What happens if CommVault cannot be reached while a job runs?**  
The connector retries a failed status check up to 3 times in a row. If the next check also fails, the job ends with exit code `18` (**Web Server Error**).

**Where do I find the result of a backup?**  
The job log holds the CommVault job summary, including the job ID, the status, the number of files and failed files, and the backup level. See [Define a CommVault Backup job](./task-definition.md#job-log).

## Related topics

- [Install the ACS CommVault Connector](./installation.md)
- [Define the ACS CommVault Connector agent](./agent-definition.md)
- [Define a CommVault Backup job](./task-definition.md)

## Glossary

**ACS** — The OpCon framework that hosts connector plugins and provides the communication layer between OpCon and external applications.

**Client** — In CommVault, the computer on which the required CommVault agent is installed.

**Instance** — A CommVault agent instance associated with the backup job.

**Subclient** — In CommVault, a logical container that identifies the production data to protect.

**Web Console API** — The CommVault REST interface that the connector uses to sign in, start backup jobs and read their status.
