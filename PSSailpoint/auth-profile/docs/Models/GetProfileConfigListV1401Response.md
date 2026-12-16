---
id: get-profile-config-list-v1401-response
title: GetProfileConfigListV1401Response
pagination_label: GetProfileConfigListV1401Response
sidebar_label: GetProfileConfigListV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetProfileConfigListV1401Response', 'GetProfileConfigListV1401Response'] 
slug: /tools/sdk/powershell/authprofile/models/get-profile-config-list-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetProfileConfigListV1401Response', 'GetProfileConfigListV1401Response']
---


# GetProfileConfigListV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetProfileConfigListV1401Response = Initialize-GetProfileConfigListV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetProfileConfigListV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

