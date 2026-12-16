---
id: account-delete-config-dto-approval-config
title: AccountDeleteConfigDtoApprovalConfig
pagination_label: AccountDeleteConfigDtoApprovalConfig
sidebar_label: AccountDeleteConfigDtoApprovalConfig
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'AccountDeleteConfigDtoApprovalConfig', 'AccountDeleteConfigDtoApprovalConfig'] 
slug: /tools/sdk/powershell/sources/models/account-delete-config-dto-approval-config
tags: ['SDK', 'Software Development Kit', 'AccountDeleteConfigDtoApprovalConfig', 'AccountDeleteConfigDtoApprovalConfig']
---


# AccountDeleteConfigDtoApprovalConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Approvers** | **String** | Comma-separated list of the approvers of an account deletion request, in order. Values can be `manager`, `sourceOwner`, `accountOwner` and `workgroup:{workgroupId}`. | [optional] 
**Comments** |  **Enum** [  "ALL",    "APPROVAL",    "REJECTION",    "OFF" ] | Specifies when a comment is required: for all decisions (ALL), only to approve (APPROVAL), only to reject (REJECTION), or never (OFF). | [optional] 

## Examples

- Prepare the resource
```powershell
$AccountDeleteConfigDtoApprovalConfig = Initialize-AccountDeleteConfigDtoApprovalConfig  -Approvers manager,sourceOwner `
 -Comments OFF
```

- Convert the resource to JSON
```powershell
$AccountDeleteConfigDtoApprovalConfig | ConvertTo-JSON
```


[[Back to top]](#) 

