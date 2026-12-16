---
id: nested-transform
title: NestedTransform
pagination_label: NestedTransform
sidebar_label: NestedTransform
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'NestedTransform', 'NestedTransform'] 
slug: /tools/sdk/powershell/transforms/models/nested-transform
tags: ['SDK', 'Software Development Kit', 'NestedTransform', 'NestedTransform']
---


# NestedTransform

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **String** | Optional name of the nested transform. | [optional] 
**Type** | **String** | The type of transform operation, for example `accountAttribute`, `dateFormat` or `static`. | [required]
**Attributes** | **map[string]AnyType** | The configuration of the nested transform. Values are specific to the transform type. | [optional] 

## Examples

- Prepare the resource
```powershell
$NestedTransform = Initialize-NestedTransform  -Name firstDate `
 -Type dateFormat `
 -Attributes {"inputFormat":"MM/dd/yyyy","outputFormat":"ISO8601"}
```

- Convert the resource to JSON
```powershell
$NestedTransform | ConvertTo-JSON
```


[[Back to top]](#) 

