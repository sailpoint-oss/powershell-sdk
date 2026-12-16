---
id: approval-status-dto-approval-criteria-rejection
title: ApprovalStatusDtoApprovalCriteriaRejection
pagination_label: ApprovalStatusDtoApprovalCriteriaRejection
sidebar_label: ApprovalStatusDtoApprovalCriteriaRejection
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ApprovalStatusDtoApprovalCriteriaRejection', 'ApprovalStatusDtoApprovalCriteriaRejection'] 
slug: /tools/sdk/powershell/accessrequests/models/approval-status-dto-approval-criteria-rejection
tags: ['SDK', 'Software Development Kit', 'ApprovalStatusDtoApprovalCriteriaRejection', 'ApprovalStatusDtoApprovalCriteriaRejection']
---


# ApprovalStatusDtoApprovalCriteriaRejection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CalculationType** | **String** | How the value is calculated. | [optional] 
**Value** | **Int64** | Number or percentage of rejecters needed. | [optional] 

## Examples

- Prepare the resource
```powershell
$ApprovalStatusDtoApprovalCriteriaRejection = Initialize-ApprovalStatusDtoApprovalCriteriaRejection  -CalculationType COUNT `
 -Value 1
```

- Convert the resource to JSON
```powershell
$ApprovalStatusDtoApprovalCriteriaRejection | ConvertTo-JSON
```


[[Back to top]](#) 

