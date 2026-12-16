---
id: approval-status-dto-approval-criteria-approval
title: ApprovalStatusDtoApprovalCriteriaApproval
pagination_label: ApprovalStatusDtoApprovalCriteriaApproval
sidebar_label: ApprovalStatusDtoApprovalCriteriaApproval
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ApprovalStatusDtoApprovalCriteriaApproval', 'ApprovalStatusDtoApprovalCriteriaApproval'] 
slug: /tools/sdk/powershell/accessrequests/models/approval-status-dto-approval-criteria-approval
tags: ['SDK', 'Software Development Kit', 'ApprovalStatusDtoApprovalCriteriaApproval', 'ApprovalStatusDtoApprovalCriteriaApproval']
---


# ApprovalStatusDtoApprovalCriteriaApproval

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CalculationType** | **String** | How the value is calculated. | [optional] 
**Value** | **Int64** | Number or percentage of approvers needed. | [optional] 

## Examples

- Prepare the resource
```powershell
$ApprovalStatusDtoApprovalCriteriaApproval = Initialize-ApprovalStatusDtoApprovalCriteriaApproval  -CalculationType COUNT `
 -Value 1
```

- Convert the resource to JSON
```powershell
$ApprovalStatusDtoApprovalCriteriaApproval | ConvertTo-JSON
```


[[Back to top]](#) 

