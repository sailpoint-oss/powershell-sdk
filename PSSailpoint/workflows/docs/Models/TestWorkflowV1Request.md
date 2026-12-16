---
id: test-workflow-v1-request
title: TestWorkflowV1Request
pagination_label: TestWorkflowV1Request
sidebar_label: TestWorkflowV1Request
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'TestWorkflowV1Request', 'TestWorkflowV1Request'] 
slug: /tools/sdk/powershell/workflows/models/test-workflow-v1-request
tags: ['SDK', 'Software Development Kit', 'TestWorkflowV1Request', 'TestWorkflowV1Request']
---


# TestWorkflowV1Request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarInput** | **SystemCollectionsHashtable** | The test input for the workflow. It should resemble the payload that the trigger sends. It is optional; without it, the workflow runs with no trigger input. | [optional] 
**Options** | [**TestWorkflowV1RequestOptions**](test-workflow-v1-request-options) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$TestWorkflowV1Request = Initialize-TestWorkflowV1Request  -VarInput null `
 -Options null
```

- Convert the resource to JSON
```powershell
$TestWorkflowV1Request | ConvertTo-JSON
```


[[Back to top]](#) 

