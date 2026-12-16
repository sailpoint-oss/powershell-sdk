---
id: schedule3-config
title: Schedule3Config
pagination_label: Schedule3Config
sidebar_label: Schedule3Config
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'Schedule3Config', 'Schedule3Config'] 
slug: /tools/sdk/powershell/sources/models/schedule3-config
tags: ['SDK', 'Software Development Kit', 'Schedule3Config', 'Schedule3Config']
---


# Schedule3Config

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DatasetIds** | **[]String** | IDs of the datasets that the scheduled aggregation covers. | [optional] 

## Examples

- Prepare the resource
```powershell
$Schedule3Config = Initialize-Schedule3Config  -DatasetIds []
```

- Convert the resource to JSON
```powershell
$Schedule3Config | ConvertTo-JSON
```


[[Back to top]](#) 

