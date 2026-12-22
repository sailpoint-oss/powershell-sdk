---
id: connector-rule-draft-submission
title: ConnectorRuleDraftSubmission
pagination_label: ConnectorRuleDraftSubmission
sidebar_label: ConnectorRuleDraftSubmission
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ConnectorRuleDraftSubmission', 'ConnectorRuleDraftSubmission'] 
slug: /tools/sdk/powershell/connectorrulemanagement/models/connector-rule-draft-submission
tags: ['SDK', 'Software Development Kit', 'ConnectorRuleDraftSubmission', 'ConnectorRuleDraftSubmission']
---


# ConnectorRuleDraftSubmission

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** | The ID of the connector rule. For a new rule, this is the ID the rule has once the change is approved. Use it to get the pending change. | [required]
**Status** |  **Enum** [  "PENDING_REVIEW",    "PENDING_APPROVAL" ] | Status of the submitted change. `PENDING_REVIEW` means the rule is being reviewed automatically and has not been sent to approvers yet. `PENDING_APPROVAL` means it is waiting for approvers. | [required]

## Examples

- Prepare the resource
```powershell
$ConnectorRuleDraftSubmission = Initialize-ConnectorRuleDraftSubmission  -Id 8113d48c0b914f17b4c6072d4dcb9dfe `
 -Status PENDING_APPROVAL
```

- Convert the resource to JSON
```powershell
$ConnectorRuleDraftSubmission | ConvertTo-JSON
```


[[Back to top]](#) 

