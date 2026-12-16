---
id: get-search-attribute-config-v1401-response
title: GetSearchAttributeConfigV1401Response
pagination_label: GetSearchAttributeConfigV1401Response
sidebar_label: GetSearchAttributeConfigV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetSearchAttributeConfigV1401Response', 'GetSearchAttributeConfigV1401Response'] 
slug: /tools/sdk/powershell/searchattributeconfiguration/models/get-search-attribute-config-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetSearchAttributeConfigV1401Response', 'GetSearchAttributeConfigV1401Response']
---


# GetSearchAttributeConfigV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetSearchAttributeConfigV1401Response = Initialize-GetSearchAttributeConfigV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetSearchAttributeConfigV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

