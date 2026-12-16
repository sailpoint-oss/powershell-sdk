---
id: date-compare-first-date
title: DateCompareFirstDate
pagination_label: DateCompareFirstDate
sidebar_label: DateCompareFirstDate
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'DateCompareFirstDate', 'DateCompareFirstDate'] 
slug: /tools/sdk/powershell/transforms/models/date-compare-first-date
tags: ['SDK', 'Software Development Kit', 'DateCompareFirstDate', 'DateCompareFirstDate']
---


# DateCompareFirstDate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **String** | Optional name of the nested transform. | [optional] 
**Type** | **String** | The type of transform operation, for example `accountAttribute`, `dateFormat` or `static`. | [required]
**Attributes** | **map[string]AnyType** | The configuration of the nested transform. Values are specific to the transform type. | [optional] 

## Examples

- Prepare the resource
```powershell
$DateCompareFirstDate = Initialize-DateCompareFirstDate  -Name firstDate `
 -Type dateFormat `
 -Attributes {inputFormat=MM/dd/yyyy, outputFormat=ISO8601}
```

- Convert the resource to JSON
```powershell
$DateCompareFirstDate | ConvertTo-JSON
```


[[Back to top]](#) 

