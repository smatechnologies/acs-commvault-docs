---
sidebar_label: 'Release notes'
title: ACS CommVault Connector release notes
description: "Version history and change details for the ACS CommVault Connector, including new features, improvements, and bug fixes."
tags:
  - Reference
  - System Administrator
  - Automation Engineer
  - Agents
---

# ACS CommVault Connector release notes

## 27

### 27.0.1

2026 November

#### What's new

:eight_spoked_asterisk: Initial release of the ACS CommVault Connector, which starts CommVault backup jobs from OpCon through the CommVault Web Console API and follows them until they end.

:eight_spoked_asterisk: Added the **Backup** task type, with the **Client Name**, **Sub Client Name**, **Instance**, **Backup Set Name**, **Xml Template** and **Backup Type** fields.

:eight_spoked_asterisk: Added the `CV_BACKUP_TYPES` global property, which lists the values of the **Backup Type** field and offers `INCREMENTAL` and `FULL` when it is not defined.

:eight_spoked_asterisk: Added the `CV_BACKUP_FILE_NAMES` global property, which lists the XML templates offered in the **Xml Template** field.

:eight_spoked_asterisk: Added **Exit Code Failure Criteria** to the Backup job, so you decide which CommVault job statuses finish OK.

:eight_spoked_asterisk: Added the CommVault job summary, the running status and the result to the job log, and the **Retain Log Files** setting that deletes old job logs.
