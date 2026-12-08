---
id: multi-host-integrations-create-management-workgroup
title: MultiHostIntegrationsCreateManagementWorkgroup
pagination_label: MultiHostIntegrationsCreateManagementWorkgroup
sidebar_label: MultiHostIntegrationsCreateManagementWorkgroup
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'MultiHostIntegrationsCreateManagementWorkgroup', 'MultiHostIntegrationsCreateManagementWorkgroup'] 
slug: /tools/sdk/powershell/multihostintegration/models/multi-host-integrations-create-management-workgroup
tags: ['SDK', 'Software Development Kit', 'MultiHostIntegrationsCreateManagementWorkgroup', 'MultiHostIntegrationsCreateManagementWorkgroup']
---


# MultiHostIntegrationsCreateManagementWorkgroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** |  **Enum** [  "GOVERNANCE_GROUP" ] | Type of object being referenced. | [optional] 
**Id** | **String** | Management workgroup ID. | [optional] 
**Name** | **String** | Management workgroup's human-readable display name. | [optional] 

## Examples

- Prepare the resource
```powershell
$MultiHostIntegrationsCreateManagementWorkgroup = Initialize-MultiHostIntegrationsCreateManagementWorkgroup  -Type GOVERNANCE_GROUP `
 -Id 2c91808568c529c60168cca6f90c2222 `
 -Name My Management Workgroup
```

- Convert the resource to JSON
```powershell
$MultiHostIntegrationsCreateManagementWorkgroup | ConvertTo-JSON
```


[[Back to top]](#) 

