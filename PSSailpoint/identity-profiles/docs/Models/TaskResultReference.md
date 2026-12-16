---
id: task-result-reference
title: TaskResultReference
pagination_label: TaskResultReference
sidebar_label: TaskResultReference
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'TaskResultReference', 'TaskResultReference'] 
slug: /tools/sdk/powershell/identityprofiles/models/task-result-reference
tags: ['SDK', 'Software Development Kit', 'TaskResultReference', 'TaskResultReference']
---


# TaskResultReference

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** |  **Enum** [  "TASK_RESULT" ] | DTO type. Always TASK_RESULT. | [optional] 
**Id** | **String** | ID of the task result. | [optional] 
**Name** | **String** | Name of the task result. | [optional] 

## Examples

- Prepare the resource
```powershell
$TaskResultReference = Initialize-TaskResultReference  -Type TASK_RESULT `
 -Id ff8081814d977c21014da056804a0af3 `
 -Name Identity Profile Deletion c8f030f2-b1a6-4e33-99e8-6935bc18735d
```

- Convert the resource to JSON
```powershell
$TaskResultReference | ConvertTo-JSON
```


[[Back to top]](#) 

