---
id: sed-approval
title: SedApproval
pagination_label: SedApproval
sidebar_label: SedApproval
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'SedApproval', 'SedApproval'] 
slug: /tools/sdk/powershell/suggestedentitlementdescription/models/sed-approval
tags: ['SDK', 'Software Development Kit', 'SedApproval', 'SedApproval']
---


# SedApproval

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**SedApprovalItems**](sed-approval-items) |  | [required]

## Examples

- Prepare the resource
```powershell
$SedApproval = Initialize-SedApproval  -Items null
```

- Convert the resource to JSON
```powershell
$SedApproval | ConvertTo-JSON
```


[[Back to top]](#) 

