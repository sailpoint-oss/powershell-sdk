---
id: get-auth-user-v1401-response
title: GetAuthUserV1401Response
pagination_label: GetAuthUserV1401Response
sidebar_label: GetAuthUserV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetAuthUserV1401Response', 'GetAuthUserV1401Response'] 
slug: /tools/sdk/powershell/authusers/models/get-auth-user-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetAuthUserV1401Response', 'GetAuthUserV1401Response']
---


# GetAuthUserV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetAuthUserV1401Response = Initialize-GetAuthUserV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetAuthUserV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

