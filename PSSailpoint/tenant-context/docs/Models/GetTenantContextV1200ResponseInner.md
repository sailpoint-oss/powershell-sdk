---
id: get-tenant-context-v1200-response-inner
title: GetTenantContextV1200ResponseInner
pagination_label: GetTenantContextV1200ResponseInner
sidebar_label: GetTenantContextV1200ResponseInner
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetTenantContextV1200ResponseInner', 'GetTenantContextV1200ResponseInner'] 
slug: /tools/sdk/powershell/tenantcontext/models/get-tenant-context-v1200-response-inner
tags: ['SDK', 'Software Development Kit', 'GetTenantContextV1200ResponseInner', 'GetTenantContextV1200ResponseInner']
---


# GetTenantContextV1200ResponseInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **String** | The name of the context key. | [optional] 
**Value** | **String** | The value of the context key. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetTenantContextV1200ResponseInner = Initialize-GetTenantContextV1200ResponseInner  -Key IAS `
 -Value International Accounting Standards
```

- Convert the resource to JSON
```powershell
$GetTenantContextV1200ResponseInner | ConvertTo-JSON
```


[[Back to top]](#) 

