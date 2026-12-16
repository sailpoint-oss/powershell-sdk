---
id: deployed-process
title: DeployedProcess
pagination_label: DeployedProcess
sidebar_label: DeployedProcess
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'DeployedProcess', 'DeployedProcess'] 
slug: /tools/sdk/powershell/managedclients/models/deployed-process
tags: ['SDK', 'Software Development Kit', 'DeployedProcess', 'DeployedProcess']
---


# DeployedProcess

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **String** | Name of the deployed process. | [optional] 
**Version** | **String** | Version of the deployed process. | [optional] 
**Status** | **String** | Status of the deployed process, as reported by the client. | [optional] 
**UpdateVersion** | **String** | Version that the process is being updated to, if an update is pending. | [optional] 

## Examples

- Prepare the resource
```powershell
$DeployedProcess = Initialize-DeployedProcess  -Name ccg `
 -Version 1068 `
 -Status RUNNING `
 -UpdateVersion 1069
```

- Convert the resource to JSON
```powershell
$DeployedProcess | ConvertTo-JSON
```


[[Back to top]](#) 

