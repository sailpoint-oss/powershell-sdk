---
id: get-machine-classification-config-v1401-response
title: GetMachineClassificationConfigV1401Response
pagination_label: GetMachineClassificationConfigV1401Response
sidebar_label: GetMachineClassificationConfigV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetMachineClassificationConfigV1401Response', 'GetMachineClassificationConfigV1401Response'] 
slug: /tools/sdk/powershell/machineclassificationconfig/models/get-machine-classification-config-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetMachineClassificationConfigV1401Response', 'GetMachineClassificationConfigV1401Response']
---


# GetMachineClassificationConfigV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetMachineClassificationConfigV1401Response = Initialize-GetMachineClassificationConfigV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetMachineClassificationConfigV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

