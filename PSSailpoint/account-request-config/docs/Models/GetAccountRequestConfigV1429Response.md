---
id: get-account-request-config-v1429-response
title: GetAccountRequestConfigV1429Response
pagination_label: GetAccountRequestConfigV1429Response
sidebar_label: GetAccountRequestConfigV1429Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetAccountRequestConfigV1429Response', 'GetAccountRequestConfigV1429Response'] 
slug: /tools/sdk/powershell/accountrequestconfig/models/get-account-request-config-v1429-response
tags: ['SDK', 'Software Development Kit', 'GetAccountRequestConfigV1429Response', 'GetAccountRequestConfigV1429Response']
---


# GetAccountRequestConfigV1429Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **AnyType** | A message describing the error | [optional] 

## Examples

- Prepare the resource
```powershell
$GetAccountRequestConfigV1429Response = Initialize-GetAccountRequestConfigV1429Response  -Message  Rate Limit Exceeded 
```

- Convert the resource to JSON
```powershell
$GetAccountRequestConfigV1429Response | ConvertTo-JSON
```


[[Back to top]](#) 

