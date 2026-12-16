---
id: list-machine-account-mappings-v1401-response
title: ListMachineAccountMappingsV1401Response
pagination_label: ListMachineAccountMappingsV1401Response
sidebar_label: ListMachineAccountMappingsV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListMachineAccountMappingsV1401Response', 'ListMachineAccountMappingsV1401Response'] 
slug: /tools/sdk/powershell/machineaccountmappings/models/list-machine-account-mappings-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListMachineAccountMappingsV1401Response', 'ListMachineAccountMappingsV1401Response']
---


# ListMachineAccountMappingsV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$ListMachineAccountMappingsV1401Response = Initialize-ListMachineAccountMappingsV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$ListMachineAccountMappingsV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

