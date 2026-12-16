---
id: subscription-workflow-config
title: SubscriptionWorkflowConfig
pagination_label: SubscriptionWorkflowConfig
sidebar_label: SubscriptionWorkflowConfig
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'SubscriptionWorkflowConfig', 'SubscriptionWorkflowConfig'] 
slug: /tools/sdk/powershell/triggers/models/subscription-workflow-config
tags: ['SDK', 'Software Development Kit', 'SubscriptionWorkflowConfig', 'SubscriptionWorkflowConfig']
---


# SubscriptionWorkflowConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**WorkflowId** | **String** | ID of the workflow that the trigger invokes. | [required]

## Examples

- Prepare the resource
```powershell
$SubscriptionWorkflowConfig = Initialize-SubscriptionWorkflowConfig  -WorkflowId 0e6a1e3a-6b8d-4f4b-9b7c-2c4e8a3f1d2a
```

- Convert the resource to JSON
```powershell
$SubscriptionWorkflowConfig | ConvertTo-JSON
```


[[Back to top]](#) 

