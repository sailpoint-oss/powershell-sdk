---
id: get-account-request-config-v2401-response
title: GetAccountRequestConfigV2401Response
pagination_label: GetAccountRequestConfigV2401Response
sidebar_label: GetAccountRequestConfigV2401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetAccountRequestConfigV2401Response', 'GetAccountRequestConfigV2401Response'] 
slug: /tools/sdk/powershell/accountrequestconfig/models/get-account-request-config-v2401-response
tags: ['SDK', 'Software Development Kit', 'GetAccountRequestConfigV2401Response', 'GetAccountRequestConfigV2401Response']
---


# GetAccountRequestConfigV2401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 

## Examples

- Prepare the resource
```powershell
$GetAccountRequestConfigV2401Response = Initialize-GetAccountRequestConfigV2401Response  -VarError JWT validation failed: JWT is expired
```

- Convert the resource to JSON
```powershell
$GetAccountRequestConfigV2401Response | ConvertTo-JSON
```


[[Back to top]](#) 

