---
id: list-machine-identity-subtypes-v1401-response
title: ListMachineIdentitySubtypesV1401Response
pagination_label: ListMachineIdentitySubtypesV1401Response
sidebar_label: ListMachineIdentitySubtypesV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListMachineIdentitySubtypesV1401Response', 'ListMachineIdentitySubtypesV1401Response'] 
slug: /tools/sdk/powershell/machineidentitymetadata/models/list-machine-identity-subtypes-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListMachineIdentitySubtypesV1401Response', 'ListMachineIdentitySubtypesV1401Response']
---


# ListMachineIdentitySubtypesV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$ListMachineIdentitySubtypesV1401Response = Initialize-ListMachineIdentitySubtypesV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$ListMachineIdentitySubtypesV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

