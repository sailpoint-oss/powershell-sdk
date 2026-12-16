---
id: create-external-execute-workflow-v1401-response-any-of
title: CreateExternalExecuteWorkflowV1401ResponseAnyOf
pagination_label: CreateExternalExecuteWorkflowV1401ResponseAnyOf
sidebar_label: CreateExternalExecuteWorkflowV1401ResponseAnyOf
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'CreateExternalExecuteWorkflowV1401ResponseAnyOf', 'CreateExternalExecuteWorkflowV1401ResponseAnyOf'] 
slug: /tools/sdk/powershell/workflows/models/create-external-execute-workflow-v1401-response-any-of
tags: ['SDK', 'Software Development Kit', 'CreateExternalExecuteWorkflowV1401ResponseAnyOf', 'CreateExternalExecuteWorkflowV1401ResponseAnyOf']
---


# CreateExternalExecuteWorkflowV1401ResponseAnyOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 

## Examples

- Prepare the resource
```powershell
$CreateExternalExecuteWorkflowV1401ResponseAnyOf = Initialize-CreateExternalExecuteWorkflowV1401ResponseAnyOf  -VarError JWT validation failed: JWT is expired
```

- Convert the resource to JSON
```powershell
$CreateExternalExecuteWorkflowV1401ResponseAnyOf | ConvertTo-JSON
```


[[Back to top]](#) 

