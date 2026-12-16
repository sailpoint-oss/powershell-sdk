---
id: approval-items-payload
title: ApprovalItemsPayload
pagination_label: ApprovalItemsPayload
sidebar_label: ApprovalItemsPayload
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ApprovalItemsPayload', 'ApprovalItemsPayload'] 
slug: /tools/sdk/powershell/workitems/models/approval-items-payload
tags: ['SDK', 'Software Development Kit', 'ApprovalItemsPayload', 'ApprovalItemsPayload']
---


# ApprovalItemsPayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApprovalItemIds** | **[]String** | IDs of the approval items to approve or reject. The IDs must belong to the work item in the path. | [optional] 

## Examples

- Prepare the resource
```powershell
$ApprovalItemsPayload = Initialize-ApprovalItemsPayload  -ApprovalItemIds ["1a453d4d756240ac8a68ee829899f083","2b564e5e867351bd9b79ff939900a194"]
```

- Convert the resource to JSON
```powershell
$ApprovalItemsPayload | ConvertTo-JSON
```


[[Back to top]](#) 

