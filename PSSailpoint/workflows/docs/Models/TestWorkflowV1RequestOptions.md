---
id: test-workflow-v1-request-options
title: TestWorkflowV1RequestOptions
pagination_label: TestWorkflowV1RequestOptions
sidebar_label: TestWorkflowV1RequestOptions
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'TestWorkflowV1RequestOptions', 'TestWorkflowV1RequestOptions'] 
slug: /tools/sdk/powershell/workflows/models/test-workflow-v1-request-options
tags: ['SDK', 'Software Development Kit', 'TestWorkflowV1RequestOptions', 'TestWorkflowV1RequestOptions']
---


# TestWorkflowV1RequestOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Simulated** | [**map[string]TestWorkflowV1RequestOptionsSimulatedValue**](test-workflow-v1-request-options-simulated-value) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$TestWorkflowV1RequestOptions = Initialize-TestWorkflowV1RequestOptions  -Simulated null
```

- Convert the resource to JSON
```powershell
$TestWorkflowV1RequestOptions | ConvertTo-JSON
```


[[Back to top]](#) 

