---
id: approval-status-dto-approver-comments-inner
title: ApprovalStatusDtoApproverCommentsInner
pagination_label: ApprovalStatusDtoApproverCommentsInner
sidebar_label: ApprovalStatusDtoApproverCommentsInner
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ApprovalStatusDtoApproverCommentsInner', 'ApprovalStatusDtoApproverCommentsInner'] 
slug: /tools/sdk/powershell/accessrequests/models/approval-status-dto-approver-comments-inner
tags: ['SDK', 'Software Development Kit', 'ApprovalStatusDtoApproverCommentsInner', 'ApprovalStatusDtoApproverCommentsInner']
---


# ApprovalStatusDtoApproverCommentsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Comment** | **String** | The comment text. | [optional] 
**Author** | [**ApprovalStatusDtoApproverCommentsInnerAuthor**](approval-status-dto-approver-comments-inner-author) |  | [optional] 
**CreatedDate** | **System.DateTime** | When the comment was added. | [optional] 

## Examples

- Prepare the resource
```powershell
$ApprovalStatusDtoApproverCommentsInner = Initialize-ApprovalStatusDtoApproverCommentsInner  -Comment Approved for the Q3 project. `
 -Author null `
 -CreatedDate 2024-03-07T05:00Z
```

- Convert the resource to JSON
```powershell
$ApprovalStatusDtoApproverCommentsInner | ConvertTo-JSON
```


[[Back to top]](#) 

