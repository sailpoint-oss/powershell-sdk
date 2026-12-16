---
id: sod-violation-check
title: SodViolationCheck
pagination_label: SodViolationCheck
sidebar_label: SodViolationCheck
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'SodViolationCheck', 'SodViolationCheck'] 
slug: /tools/sdk/powershell/sodviolations/models/sod-violation-check
tags: ['SDK', 'Software Development Kit', 'SodViolationCheck', 'SodViolationCheck']
---


# SodViolationCheck

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RequestId** | **String** | The id of the original request | [required]
**Timestamp** | **System.DateTime** | The date-time when the service received this violation check request. | [optional] [readonly] 

## Examples

- Prepare the resource
```powershell
$SodViolationCheck = Initialize-SodViolationCheck  -RequestId 089899f13a8f4da7824996191587bab9 `
 -Timestamp 2020-01-01T00:00Z
```

- Convert the resource to JSON
```powershell
$SodViolationCheck | ConvertTo-JSON
```


[[Back to top]](#) 

