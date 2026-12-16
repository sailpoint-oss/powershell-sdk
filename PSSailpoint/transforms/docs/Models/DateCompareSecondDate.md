---
id: date-compare-second-date
title: DateCompareSecondDate
pagination_label: DateCompareSecondDate
sidebar_label: DateCompareSecondDate
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'DateCompareSecondDate', 'DateCompareSecondDate'] 
slug: /tools/sdk/powershell/transforms/models/date-compare-second-date
tags: ['SDK', 'Software Development Kit', 'DateCompareSecondDate', 'DateCompareSecondDate']
---


# DateCompareSecondDate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **String** | Optional name of the nested transform. | [optional] 
**Type** | **String** | The type of transform operation, for example `accountAttribute`, `dateFormat` or `static`. | [required]
**Attributes** | **map[string]AnyType** | The configuration of the nested transform. Values are specific to the transform type. | [optional] 

## Examples

- Prepare the resource
```powershell
$DateCompareSecondDate = Initialize-DateCompareSecondDate  -Name firstDate `
 -Type dateFormat `
 -Attributes {inputFormat=MM/dd/yyyy, outputFormat=ISO8601}
```

- Convert the resource to JSON
```powershell
$DateCompareSecondDate | ConvertTo-JSON
```


[[Back to top]](#) 

