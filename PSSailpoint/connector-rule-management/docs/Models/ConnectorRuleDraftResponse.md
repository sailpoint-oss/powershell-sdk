---
id: connector-rule-draft-response
title: ConnectorRuleDraftResponse
pagination_label: ConnectorRuleDraftResponse
sidebar_label: ConnectorRuleDraftResponse
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ConnectorRuleDraftResponse', 'ConnectorRuleDraftResponse'] 
slug: /tools/sdk/powershell/connectorrulemanagement/models/connector-rule-draft-response
tags: ['SDK', 'Software Development Kit', 'ConnectorRuleDraftResponse', 'ConnectorRuleDraftResponse']
---


# ConnectorRuleDraftResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Rule** | [**ConnectorRuleResponse**](connector-rule-response) |  | [required]
**Draft** | [**ConnectorRuleDraftMetadata**](connector-rule-draft-metadata) |  | [required]

## Examples

- Prepare the resource
```powershell
$ConnectorRuleDraftResponse = Initialize-ConnectorRuleDraftResponse  -Rule null `
 -Draft null
```

- Convert the resource to JSON
```powershell
$ConnectorRuleDraftResponse | ConvertTo-JSON
```


[[Back to top]](#) 

