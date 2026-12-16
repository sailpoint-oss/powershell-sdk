---
id: get-password-org-config-v1401-response
title: GetPasswordOrgConfigV1401Response
pagination_label: GetPasswordOrgConfigV1401Response
sidebar_label: GetPasswordOrgConfigV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetPasswordOrgConfigV1401Response', 'GetPasswordOrgConfigV1401Response'] 
slug: /tools/sdk/powershell/passwordconfiguration/models/get-password-org-config-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetPasswordOrgConfigV1401Response', 'GetPasswordOrgConfigV1401Response']
---


# GetPasswordOrgConfigV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetPasswordOrgConfigV1401Response = Initialize-GetPasswordOrgConfigV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetPasswordOrgConfigV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

