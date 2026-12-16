---
id: parameterstoragefieldspecification-options-inner
title: ParameterstoragefieldspecificationOptionsInner
pagination_label: ParameterstoragefieldspecificationOptionsInner
sidebar_label: ParameterstoragefieldspecificationOptionsInner
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ParameterstoragefieldspecificationOptionsInner', 'ParameterstoragefieldspecificationOptionsInner'] 
slug: /tools/sdk/powershell/parameterstorage/models/parameterstoragefieldspecification-options-inner
tags: ['SDK', 'Software Development Kit', 'ParameterstoragefieldspecificationOptionsInner', 'ParameterstoragefieldspecificationOptionsInner']
---


# ParameterstoragefieldspecificationOptionsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Label** | **String** | The display name of the option, in the language of the request. | [optional] 
**Value** | **String** | The value to store in the field. | [optional] 

## Examples

- Prepare the resource
```powershell
$ParameterstoragefieldspecificationOptionsInner = Initialize-ParameterstoragefieldspecificationOptionsInner  -Label Header `
 -Value HEADER
```

- Convert the resource to JSON
```powershell
$ParameterstoragefieldspecificationOptionsInner | ConvertTo-JSON
```


[[Back to top]](#) 

