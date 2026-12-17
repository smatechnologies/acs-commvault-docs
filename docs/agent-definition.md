---
title: Define the ACS CommVault Connector agent
sidebar_label: Agent definition
description: "Create the CommVault batch user and the agent definition that let OpCon run CommVault Backup jobs."
tags:
  - Procedural
  - System Administrator
  - Automation Engineer
  - Agents
---

# Define the ACS CommVault Connector agent

**Theme:** Configure  
**Who Is It For?** System Administrator, Automation Engineer

## What is it?

Before OpCon can run CommVault Backup jobs, you must define two objects in Solution Manager: a batch user that holds the CommVault user's credentials, and an agent definition that connects to the CommVault Web Console and to the OpCon REST API.

- Use this procedure when setting up the connector for the first time
- Use this procedure when connecting to another CommVault server

All definitions are performed in Solution Manager.

**Prerequisite:** The connector is installed. See [Install the ACS CommVault Connector](./installation.md).

## Define the CommVault batch user

The connector signs in to the CommVault Web Console with the credentials of a batch user.

To define the CommVault batch user, complete the following steps:

1. In Solution Manager, select **Library**.
2. From the **Security** menu, select **Batch Users**.
3. Select **+Add**.
4. Select **CommVault** from the **Select the OS** list.
5. In the **Identifier** field, enter the CommVault user name.
6. Enter the password of that CommVault user in the **Password** and **Confirm Password** fields.
7. Select the **Save** button. The batch user is added.

## Define the agent

To define the agent, complete the following steps:

1. In Solution Manager, select **Library**.
2. From the **Administration** menu, select **Agents**.
3. Select **+Add**.
4. In the **Name** field, enter a unique name for the connection.
5. In the **Type** field, select **CommVault** from the list.
6. Select **General Settings**.
7. Verify that the **NetCom Name** field is set to **Default**, or enter the name of the SMA Relay if a relay is in use.
8. Select **CommVault Settings**.
9. Complete the fields described in [Agent settings](#agent-settings).
10. Select the **Save** button.
11. Select **Communication Settings**.
12. Select the **Change Communication Status** button and select **Enable Full Comm**. The agent connection is established.

## Agent settings

| Field | Description | Required | Default |
|---|---|---|---|
| **Server Address** | The address of the CommVault server that hosts the Web Console. The connector calls the Web Console API at `https://<Server Address>/webconsole/api/`, or `http://` when **Use TLS** is cleared. To use a port other than the default, enter `<host>:<port>` | Yes | |
| **Server Name** | The name of the CommVault server. After signing in, the connector sends this name as the host name of each request to the Web Console API | Yes | |
| **Use TLS** | Select this option to connect to the Web Console over HTTPS. When it is selected, the Web Console certificate must be trusted by the server that runs the connector | No | Selected |
| **Domain Name** | The domain of the CommVault user, when the user belongs to a domain | No | |
| **Authentication** > **User** | The CommVault batch user the connector signs in with. See [Define the CommVault batch user](#define-the-commvault-batch-user) | Yes | |
| **OpCon URL** | The host name and port of the OpCon REST API, in the form `<host>:<port>`, without `https://`. The connector reads the `CV_BACKUP_FILE_NAMES` and `CV_BACKUP_TYPES` global properties from this address when a Backup job is defined | Yes | |
| **OpCon Token** | An OpCon application token the connector uses to read the global properties | Yes | |
| **Retain Log Files** | The number of days to keep job logs. When a Backup job finishes, the connector deletes the connector's job logs older than this from the `jobOutput\CommVault` folder of the connector directory | Yes | `30` |
| **Debug Mode** | Select this option to write diagnostic `DEBUG :` lines to the job log, including the requests sent to CommVault and its responses. Use it only to diagnose a problem | No | Cleared |

:::note
The connector reads the global properties for the **Xml Template** and **Backup Type** lists of a Backup job through the **OpCon URL** and **OpCon Token**. If either field is empty, both lists are empty.
:::

## FAQs

**Does the agent check the connection to CommVault?**  
No. The agent shows as communicating once its settings are saved and communication is enabled. The connection to CommVault is made when a Backup job runs. A failed sign-in ends the job with exit code `4` (**Failed to Start**), and the job log shows `Authenticating for User <user> failed : return code <code>`.

**Is the CommVault password written to the job log?**  
No. The job log shows the user name and the address the connector signs in to, but not the password, even with **Debug Mode** selected.

**What does the NetCom Name field control?**  
The **NetCom Name** field determines which OpCon communication channel the agent uses. Use **Default** for standard on-premises deployments. If your environment routes agent communication through a named relay, enter the relay name here.

## Related topics

- [ACS CommVault Connector overview](./overview.md)
- [Install the ACS CommVault Connector](./installation.md)
- [Define a CommVault Backup job](./task-definition.md)

## Glossary

**Batch user** — An OpCon security object that stores the credentials a connector uses to sign in to an external application.

**NetCom** — The OpCon network communication layer that handles message exchange between the OpCon server and agents.
