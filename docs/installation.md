---
title: Install the ACS CommVault Connector
sidebar_label: Installation
description: "Install the ACS CommVault Connector and add the XML backup templates that CommVault Backup jobs use."
tags:
  - Procedural
  - System Administrator
  - Agents
  - Installation
---

# Install the ACS CommVault Connector

**Theme:** Configure  
**Who Is It For?** System Administrator

## What is it?

The ACS CommVault Connector is distributed as a plugin directory that you deploy into your OpCon environment. After the plugin is in place, you add the XML templates that hold your CommVault backup requests.

- Use this procedure when setting up the connector in a new OpCon environment
- Use the XML template procedure each time you add or change a backup request

## Requirements

- The server that runs the connector (the OpCon server on-premises, or the relay for OpCon Cloud) must be able to reach the CommVault Web Console API at the CommVault **Server Address**, over HTTPS when **Use TLS** is selected in the agent definition, or HTTP when it is not
- When **Use TLS** is selected, the certificate of the CommVault Web Console must be valid for the **Server Address** and trusted by the server that runs the connector. The connector has no option to skip certificate validation
- The server that runs the connector must be able to reach the OpCon REST API over HTTPS at the **OpCon URL** set in the agent definition
- A CommVault user that can sign in to the Web Console and run the backups your jobs request
- An OpCon application token for the **OpCon Token** field of the agent definition

## Installation

To install the connector, complete the following steps:

1. Unzip the ACS CommVault Connector archive.
2. Copy the connector directory to the plugin directory for your deployment type:

   | Deployment | Destination directory |
   |---|---|
   | On-premises | `\SAM\plugins\` |
   | Cloud | `\Relay\plugins\` |

3. In the connector directory, create a folder named `xmlbackupdefinitions` if it does not exist.

The connector is available as the **CommVault** agent type after the services load the plugin.

## Add XML backup templates

Each Backup job selects an XML template from the `xmlbackupdefinitions` folder of the connector directory. The template is the CommVault backup request the connector sends. When a job runs, the connector fills in the template with the job's values and sends it to CommVault.

A template must meet the following requirements:

- It is a valid XML file with no `DOCTYPE` declaration
- It is directly inside the `xmlbackupdefinitions` folder, not in a subfolder
- It contains an `<associations>` element. The connector sets these child elements of the first `<associations>` element: `backupsetName` to **Backup Set Name**, `clientName` to **Client Name**, `instanceName` to **Instance**, and `subclientName` to **Sub Client Name**
- It contains a `<backupOpts>` element. The connector sets its `backupLevel` child element to **Backup Type**

Element names are matched without regard to case. Any other content of the template is sent to CommVault as it is.

To add an XML template, complete the following steps:

1. Copy the template file to the `xmlbackupdefinitions` folder of the connector directory.
2. Add the file name to the `CV_BACKUP_FILE_NAMES` global property. See [Global properties](./task-definition.md#global-properties).

The template is available in the **Xml Template** list of a Backup job.

## Log files

The connector writes one job log for each Backup job run, named `CommVault-<id>.log`, to the `jobOutput\CommVault` folder of the connector directory. The connector deletes logs older than the number of days set in **Retain Log Files** in the agent definition. See [Define the ACS CommVault Connector agent](./agent-definition.md).

## FAQs

**Can a template be in another folder?**  
No. The **Xml Template** value must be the name of a file directly inside the `xmlbackupdefinitions` folder. A path to another folder ends the job with exit code `4` (**Failed to Start**) and the message `XML template <name> must be a file name inside the xml backup definitions directory`.

**What happens if the template file is missing?**  
The job ends with exit code `4` (**Failed to Start**) and the job log shows `XML template <name> does not exist`.

## Related topics

- [ACS CommVault Connector overview](./overview.md)
- [Define the ACS CommVault Connector agent](./agent-definition.md)
- [Define a CommVault Backup job](./task-definition.md)
