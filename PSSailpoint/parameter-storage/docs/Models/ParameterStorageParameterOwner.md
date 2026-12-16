---
id: parameter-storage-parameter-owner
title: ParameterStorageParameterOwner
pagination_label: ParameterStorageParameterOwner
sidebar_label: ParameterStorageParameterOwner
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ParameterStorageParameterOwner', 'ParameterStorageParameterOwner'] 
slug: /tools/sdk/powershell/parameterstorage/models/parameter-storage-parameter-owner
tags: ['SDK', 'Software Development Kit', 'ParameterStorageParameterOwner', 'ParameterStorageParameterOwner']
---


# ParameterStorageParameterOwner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** | The ID of the owner identity. | [optional] 
**Type** | **String** | The type of the owner object. | [optional] 
**Name** | **String** | The name of the owner identity. | [optional] 
**Deleted** | **Boolean** | Whether the owner identity was deleted. | [optional] [default to $false]

## Examples

- Prepare the resource
```powershell
$ParameterStorageParameterOwner = Initialize-ParameterStorageParameterOwner  -Id c0b4568a4fe7458c434ee77d1fbt156b `
 -Type IDENTITY `
 -Name john.doe `
 -Deleted false
```

- Convert the resource to JSON
```powershell
$ParameterStorageParameterOwner | ConvertTo-JSON
```


[[Back to top]](#) 

