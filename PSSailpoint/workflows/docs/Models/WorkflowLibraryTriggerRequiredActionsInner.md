---
id: workflow-library-trigger-required-actions-inner
title: WorkflowLibraryTriggerRequiredActionsInner
pagination_label: WorkflowLibraryTriggerRequiredActionsInner
sidebar_label: WorkflowLibraryTriggerRequiredActionsInner
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'WorkflowLibraryTriggerRequiredActionsInner', 'WorkflowLibraryTriggerRequiredActionsInner'] 
slug: /tools/sdk/powershell/workflows/models/workflow-library-trigger-required-actions-inner
tags: ['SDK', 'Software Development Kit', 'WorkflowLibraryTriggerRequiredActionsInner', 'WorkflowLibraryTriggerRequiredActionsInner']
---


# WorkflowLibraryTriggerRequiredActionsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** | Action ID. | [optional] 
**Version** | **Int32** | Action version. | [optional] 

## Examples

- Prepare the resource
```powershell
$WorkflowLibraryTriggerRequiredActionsInner = Initialize-WorkflowLibraryTriggerRequiredActionsInner  -Id sp:generic-approval `
 -Version 1
```

- Convert the resource to JSON
```powershell
$WorkflowLibraryTriggerRequiredActionsInner | ConvertTo-JSON
```


[[Back to top]](#) 

