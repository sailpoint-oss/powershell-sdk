---
id: list-requestable-objects-v1401-response
title: ListRequestableObjectsV1401Response
pagination_label: ListRequestableObjectsV1401Response
sidebar_label: ListRequestableObjectsV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListRequestableObjectsV1401Response', 'ListRequestableObjectsV1401Response'] 
slug: /tools/sdk/powershell/requestableobjects/models/list-requestable-objects-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListRequestableObjectsV1401Response', 'ListRequestableObjectsV1401Response']
---


# ListRequestableObjectsV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$ListRequestableObjectsV1401Response = Initialize-ListRequestableObjectsV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$ListRequestableObjectsV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

