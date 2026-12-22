---
id: connector-rule-draft-comment
title: ConnectorRuleDraftComment
pagination_label: ConnectorRuleDraftComment
sidebar_label: ConnectorRuleDraftComment
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ConnectorRuleDraftComment', 'ConnectorRuleDraftComment'] 
slug: /tools/sdk/powershell/connectorrulemanagement/models/connector-rule-draft-comment
tags: ['SDK', 'Software Development Kit', 'ConnectorRuleDraftComment', 'ConnectorRuleDraftComment']
---


# ConnectorRuleDraftComment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Author** | **String** | Name of the person who made the comment. | [optional] 
**Comment** | **String** | The comment text. | [optional] 
**Created** | **System.DateTime** | An ISO 8601 UTC timestamp when the comment was made. | [optional] 

## Examples

- Prepare the resource
```powershell
$ConnectorRuleDraftComment = Initialize-ConnectorRuleDraftComment  -Author Jane Doe `
 -Comment This rule calls an API that is not allowed in production. `
 -Created 2026-12-09T10:12:40Z
```

- Convert the resource to JSON
```powershell
$ConnectorRuleDraftComment | ConvertTo-JSON
```


[[Back to top]](#) 

