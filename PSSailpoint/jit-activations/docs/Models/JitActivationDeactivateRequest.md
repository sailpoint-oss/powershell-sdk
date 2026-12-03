---
id: jit-activation-deactivate-request
title: JitActivationDeactivateRequest
pagination_label: JitActivationDeactivateRequest
sidebar_label: JitActivationDeactivateRequest
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'JitActivationDeactivateRequest', 'JitActivationDeactivateRequest'] 
slug: /tools/sdk/powershell/jitactivations/models/jit-activation-deactivate-request
tags: ['SDK', 'Software Development Kit', 'JitActivationDeactivateRequest', 'JitActivationDeactivateRequest']
---


# JitActivationDeactivateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConnectionId** | **String** | Entitlement connection identifier for the activation to deactivate. | [required]
**RequestOrigin** | **String** | Origin of the request. | [optional] [default to "api"]
**MetaData** | [**JitActivationCallerMetadata**](jit-activation-caller-metadata) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$JitActivationDeactivateRequest = Initialize-JitActivationDeactivateRequest  -ConnectionId 8c190e6787aa4ed9a90bd9d5344523fb `
 -RequestOrigin slack `
 -MetaData null
```

- Convert the resource to JSON
```powershell
$JitActivationDeactivateRequest | ConvertTo-JSON
```


[[Back to top]](#) 

