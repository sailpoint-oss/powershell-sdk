---
id: jit-activation-extend-request
title: JitActivationExtendRequest
pagination_label: JitActivationExtendRequest
sidebar_label: JitActivationExtendRequest
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'JitActivationExtendRequest', 'JitActivationExtendRequest'] 
slug: /tools/sdk/powershell/jitactivations/models/jit-activation-extend-request
tags: ['SDK', 'Software Development Kit', 'JitActivationExtendRequest', 'JitActivationExtendRequest']
---


# JitActivationExtendRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConnectionId** | **String** | Entitlement connection identifier for the activation to extend. | [required]
**ActivationPeriodExtensionMins** | **Int32** | Number of minutes to extend the activation period. | [required]
**RequestOrigin** | **String** | Origin of the request. | [optional] [default to "api"]
**MetaData** | [**JitActivationCallerMetadata**](jit-activation-caller-metadata) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$JitActivationExtendRequest = Initialize-JitActivationExtendRequest  -ConnectionId 8c190e6787aa4ed9a90bd9d5344523fb `
 -ActivationPeriodExtensionMins 120 `
 -RequestOrigin slack `
 -MetaData null
```

- Convert the resource to JSON
```powershell
$JitActivationExtendRequest | ConvertTo-JSON
```


[[Back to top]](#) 

