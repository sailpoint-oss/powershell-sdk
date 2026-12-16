---
id: get-classify-machine-account-from-source-status-v1401-response
title: GetClassifyMachineAccountFromSourceStatusV1401Response
pagination_label: GetClassifyMachineAccountFromSourceStatusV1401Response
sidebar_label: GetClassifyMachineAccountFromSourceStatusV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetClassifyMachineAccountFromSourceStatusV1401Response', 'GetClassifyMachineAccountFromSourceStatusV1401Response'] 
slug: /tools/sdk/powershell/classifysource/models/get-classify-machine-account-from-source-status-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetClassifyMachineAccountFromSourceStatusV1401Response', 'GetClassifyMachineAccountFromSourceStatusV1401Response']
---


# GetClassifyMachineAccountFromSourceStatusV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetClassifyMachineAccountFromSourceStatusV1401Response = Initialize-GetClassifyMachineAccountFromSourceStatusV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetClassifyMachineAccountFromSourceStatusV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

