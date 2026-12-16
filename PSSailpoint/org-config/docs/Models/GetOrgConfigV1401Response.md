---
id: get-org-config-v1401-response
title: GetOrgConfigV1401Response
pagination_label: GetOrgConfigV1401Response
sidebar_label: GetOrgConfigV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetOrgConfigV1401Response', 'GetOrgConfigV1401Response'] 
slug: /tools/sdk/powershell/orgconfig/models/get-org-config-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetOrgConfigV1401Response', 'GetOrgConfigV1401Response']
---


# GetOrgConfigV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetOrgConfigV1401Response = Initialize-GetOrgConfigV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetOrgConfigV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

