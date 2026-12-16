---
id: search-form-definitions-by-tenant-v1401-response
title: SearchFormDefinitionsByTenantV1401Response
pagination_label: SearchFormDefinitionsByTenantV1401Response
sidebar_label: SearchFormDefinitionsByTenantV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'SearchFormDefinitionsByTenantV1401Response', 'SearchFormDefinitionsByTenantV1401Response'] 
slug: /tools/sdk/powershell/customforms/models/search-form-definitions-by-tenant-v1401-response
tags: ['SDK', 'Software Development Kit', 'SearchFormDefinitionsByTenantV1401Response', 'SearchFormDefinitionsByTenantV1401Response']
---


# SearchFormDefinitionsByTenantV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **String** | A message describing the error. Returned by the API gateway. | [optional] 
**DetailCode** | **String** |  | [optional] 
**Messages** | [**[]ErrorMessage**](error-message) |  | [optional] 
**StatusCode** | **Int64** |  | [optional] 
**TrackingId** | **String** |  | [optional] 

## Examples

- Prepare the resource
```powershell
$SearchFormDefinitionsByTenantV1401Response = Initialize-SearchFormDefinitionsByTenantV1401Response  -VarError JWT validation failed: JWT is expired `
 -DetailCode null `
 -Messages null `
 -StatusCode null `
 -TrackingId null
```

- Convert the resource to JSON
```powershell
$SearchFormDefinitionsByTenantV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

