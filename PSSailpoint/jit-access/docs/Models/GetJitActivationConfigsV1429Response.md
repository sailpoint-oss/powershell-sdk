---
id: get-jit-activation-configs-v1429-response
title: GetJitActivationConfigsV1429Response
pagination_label: GetJitActivationConfigsV1429Response
sidebar_label: GetJitActivationConfigsV1429Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetJitActivationConfigsV1429Response', 'GetJitActivationConfigsV1429Response'] 
slug: /tools/sdk/powershell/jitaccess/models/get-jit-activation-configs-v1429-response
tags: ['SDK', 'Software Development Kit', 'GetJitActivationConfigsV1429Response', 'GetJitActivationConfigsV1429Response']
---


# GetJitActivationConfigsV1429Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **AnyType** | A message describing the error | [optional] 

## Examples

- Prepare the resource
```powershell
$GetJitActivationConfigsV1429Response = Initialize-GetJitActivationConfigsV1429Response  -Message  Rate Limit Exceeded 
```

- Convert the resource to JSON
```powershell
$GetJitActivationConfigsV1429Response | ConvertTo-JSON
```


[[Back to top]](#) 

