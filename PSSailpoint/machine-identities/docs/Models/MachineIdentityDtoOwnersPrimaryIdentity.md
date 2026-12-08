---
id: machine-identity-dto-owners-primary-identity
title: MachineIdentityDtoOwnersPrimaryIdentity
pagination_label: MachineIdentityDtoOwnersPrimaryIdentity
sidebar_label: MachineIdentityDtoOwnersPrimaryIdentity
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'MachineIdentityDtoOwnersPrimaryIdentity', 'MachineIdentityDtoOwnersPrimaryIdentity'] 
slug: /tools/sdk/powershell/machineidentities/models/machine-identity-dto-owners-primary-identity
tags: ['SDK', 'Software Development Kit', 'MachineIdentityDtoOwnersPrimaryIdentity', 'MachineIdentityDtoOwnersPrimaryIdentity']
---


# MachineIdentityDtoOwnersPrimaryIdentity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **DtoType** |  | [optional] 
**Id** | **String** | ID of the object to which this reference applies | [optional] 
**Name** | **String** | Human-readable display name of the object to which this reference applies | [optional] 

## Examples

- Prepare the resource
```powershell
$MachineIdentityDtoOwnersPrimaryIdentity = Initialize-MachineIdentityDtoOwnersPrimaryIdentity  -Type null `
 -Id 2c91808568c529c60168cca6f90c1313 `
 -Name William Wilson
```

- Convert the resource to JSON
```powershell
$MachineIdentityDtoOwnersPrimaryIdentity | ConvertTo-JSON
```


[[Back to top]](#) 

