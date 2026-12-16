---
id: get-tenant-context-v1401-response
title: GetTenantContextV1401Response
pagination_label: GetTenantContextV1401Response
sidebar_label: GetTenantContextV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetTenantContextV1401Response', 'GetTenantContextV1401Response'] 
slug: /tools/sdk/powershell/tenantcontext/models/get-tenant-context-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetTenantContextV1401Response', 'GetTenantContextV1401Response']
---


# GetTenantContextV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetTenantContextV1401Response = Initialize-GetTenantContextV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetTenantContextV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

