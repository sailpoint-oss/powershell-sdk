---
id: connector-rule-draft-metadata-approval
title: ConnectorRuleDraftMetadataApproval
pagination_label: ConnectorRuleDraftMetadataApproval
sidebar_label: ConnectorRuleDraftMetadataApproval
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ConnectorRuleDraftMetadataApproval', 'ConnectorRuleDraftMetadataApproval'] 
slug: /tools/sdk/powershell/connectorrulemanagement/models/connector-rule-draft-metadata-approval
tags: ['SDK', 'Software Development Kit', 'ConnectorRuleDraftMetadataApproval', 'ConnectorRuleDraftMetadataApproval']
---


# ConnectorRuleDraftMetadataApproval

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Completed** | **System.DateTime** | An ISO 8601 UTC timestamp when the approval ended. | [optional] 
**DecidedBy** | **String** | Name of the approver who rejected the change. Only set when the status is `APPROVAL_REJECTED`. | [optional] 
**Comments** | [**[]ConnectorRuleDraftComment**](connector-rule-draft-comment) | Comments made on the approval, oldest first. | [optional] 

## Examples

- Prepare the resource
```powershell
$ConnectorRuleDraftMetadataApproval = Initialize-ConnectorRuleDraftMetadataApproval  -Completed 2026-12-09T10:12:45Z `
 -DecidedBy Jane Doe `
 -Comments null
```

- Convert the resource to JSON
```powershell
$ConnectorRuleDraftMetadataApproval | ConvertTo-JSON
```


[[Back to top]](#) 

