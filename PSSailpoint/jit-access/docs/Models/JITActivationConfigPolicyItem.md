---
id: jit-activation-config-policy-item
title: JITActivationConfigPolicyItem
pagination_label: JITActivationConfigPolicyItem
sidebar_label: JITActivationConfigPolicyItem
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'JITActivationConfigPolicyItem', 'JITActivationConfigPolicyItem'] 
slug: /tools/sdk/powershell/jitaccess/models/jit-activation-config-policy-item
tags: ['SDK', 'Software Development Kit', 'JITActivationConfigPolicyItem', 'JITActivationConfigPolicyItem']
---


# JITActivationConfigPolicyItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** |  **Enum** [  "policy" ] | Config kind. This entry is the policy configuration. | [required]
**Config** | [**JITActivationConfigResponse**](jit-activation-config-response) |  | [required]

## Examples

- Prepare the resource
```powershell
$JITActivationConfigPolicyItem = Initialize-JITActivationConfigPolicyItem  -Type policy `
 -Config null
```

- Convert the resource to JSON
```powershell
$JITActivationConfigPolicyItem | ConvertTo-JSON
```


[[Back to top]](#) 

