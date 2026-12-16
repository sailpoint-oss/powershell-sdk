---
id: list-ownership-correlation-configs-v1200-response
title: ListOwnershipCorrelationConfigsV1200Response
pagination_label: ListOwnershipCorrelationConfigsV1200Response
sidebar_label: ListOwnershipCorrelationConfigsV1200Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListOwnershipCorrelationConfigsV1200Response', 'ListOwnershipCorrelationConfigsV1200Response'] 
slug: /tools/sdk/powershell/machineidentities/models/list-ownership-correlation-configs-v1200-response
tags: ['SDK', 'Software Development Kit', 'ListOwnershipCorrelationConfigsV1200Response', 'ListOwnershipCorrelationConfigsV1200Response']
---


# ListOwnershipCorrelationConfigsV1200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Configs** | [**[]CorrelationConfig**](correlation-config) | The correlation configs of the source resource. | [required]

## Examples

- Prepare the resource
```powershell
$ListOwnershipCorrelationConfigsV1200Response = Initialize-ListOwnershipCorrelationConfigsV1200Response  -Configs null
```

- Convert the resource to JSON
```powershell
$ListOwnershipCorrelationConfigsV1200Response | ConvertTo-JSON
```


[[Back to top]](#) 

