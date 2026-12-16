---
id: query-password-info-v1401-response
title: QueryPasswordInfoV1401Response
pagination_label: QueryPasswordInfoV1401Response
sidebar_label: QueryPasswordInfoV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'QueryPasswordInfoV1401Response', 'QueryPasswordInfoV1401Response'] 
slug: /tools/sdk/powershell/passwordmanagement/models/query-password-info-v1401-response
tags: ['SDK', 'Software Development Kit', 'QueryPasswordInfoV1401Response', 'QueryPasswordInfoV1401Response']
---


# QueryPasswordInfoV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$QueryPasswordInfoV1401Response = Initialize-QueryPasswordInfoV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$QueryPasswordInfoV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

