---
id: get-account-request-config-v2429-response
title: GetAccountRequestConfigV2429Response
pagination_label: GetAccountRequestConfigV2429Response
sidebar_label: GetAccountRequestConfigV2429Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetAccountRequestConfigV2429Response', 'GetAccountRequestConfigV2429Response'] 
slug: /tools/sdk/powershell/accountrequestconfig/models/get-account-request-config-v2429-response
tags: ['SDK', 'Software Development Kit', 'GetAccountRequestConfigV2429Response', 'GetAccountRequestConfigV2429Response']
---


# GetAccountRequestConfigV2429Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **AnyType** | A message describing the error | [optional] 

## Examples

- Prepare the resource
```powershell
$GetAccountRequestConfigV2429Response = Initialize-GetAccountRequestConfigV2429Response  -Message  Rate Limit Exceeded 
```

- Convert the resource to JSON
```powershell
$GetAccountRequestConfigV2429Response | ConvertTo-JSON
```


[[Back to top]](#) 

