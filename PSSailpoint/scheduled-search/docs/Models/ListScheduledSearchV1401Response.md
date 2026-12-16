---
id: list-scheduled-search-v1401-response
title: ListScheduledSearchV1401Response
pagination_label: ListScheduledSearchV1401Response
sidebar_label: ListScheduledSearchV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListScheduledSearchV1401Response', 'ListScheduledSearchV1401Response'] 
slug: /tools/sdk/powershell/scheduledsearch/models/list-scheduled-search-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListScheduledSearchV1401Response', 'ListScheduledSearchV1401Response']
---


# ListScheduledSearchV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$ListScheduledSearchV1401Response = Initialize-ListScheduledSearchV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$ListScheduledSearchV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

