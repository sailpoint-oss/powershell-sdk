---
id: workflow-library-trigger-output-translation-rules-value
title: WorkflowLibraryTriggerOutputTranslationRulesValue
pagination_label: WorkflowLibraryTriggerOutputTranslationRulesValue
sidebar_label: WorkflowLibraryTriggerOutputTranslationRulesValue
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'WorkflowLibraryTriggerOutputTranslationRulesValue', 'WorkflowLibraryTriggerOutputTranslationRulesValue'] 
slug: /tools/sdk/powershell/workflows/models/workflow-library-trigger-output-translation-rules-value
tags: ['SDK', 'Software Development Kit', 'WorkflowLibraryTriggerOutputTranslationRulesValue', 'WorkflowLibraryTriggerOutputTranslationRulesValue']
---


# WorkflowLibraryTriggerOutputTranslationRulesValue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActionId** | **String** | ID of the action whose output is used. | [optional] 
**Path** | **String** | Path of the value in the action's output. | [optional] 

## Examples

- Prepare the resource
```powershell
$WorkflowLibraryTriggerOutputTranslationRulesValue = Initialize-WorkflowLibraryTriggerOutputTranslationRulesValue  -ActionId sp:generic-approval `
 -Path approvedBy
```

- Convert the resource to JSON
```powershell
$WorkflowLibraryTriggerOutputTranslationRulesValue | ConvertTo-JSON
```


[[Back to top]](#) 

