---
id: get-peer-group-outliers-v1401-response
title: GetPeerGroupOutliersV1401Response
pagination_label: GetPeerGroupOutliersV1401Response
sidebar_label: GetPeerGroupOutliersV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetPeerGroupOutliersV1401Response', 'GetPeerGroupOutliersV1401Response'] 
slug: /tools/sdk/powershell/iaipeergroupstrategies/models/get-peer-group-outliers-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetPeerGroupOutliersV1401Response', 'GetPeerGroupOutliersV1401Response']
---


# GetPeerGroupOutliersV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetPeerGroupOutliersV1401Response = Initialize-GetPeerGroupOutliersV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetPeerGroupOutliersV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

