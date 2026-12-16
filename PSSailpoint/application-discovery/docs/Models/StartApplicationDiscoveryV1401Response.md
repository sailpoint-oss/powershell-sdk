---
id: start-application-discovery-v1401-response
title: StartApplicationDiscoveryV1401Response
pagination_label: StartApplicationDiscoveryV1401Response
sidebar_label: StartApplicationDiscoveryV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'StartApplicationDiscoveryV1401Response', 'StartApplicationDiscoveryV1401Response'] 
slug: /tools/sdk/powershell/applicationdiscovery/models/start-application-discovery-v1401-response
tags: ['SDK', 'Software Development Kit', 'StartApplicationDiscoveryV1401Response', 'StartApplicationDiscoveryV1401Response']
---


# StartApplicationDiscoveryV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$StartApplicationDiscoveryV1401Response = Initialize-StartApplicationDiscoveryV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$StartApplicationDiscoveryV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

