---
id: list-pending-approvals-v1401-response
title: ListPendingApprovalsV1401Response
pagination_label: ListPendingApprovalsV1401Response
sidebar_label: ListPendingApprovalsV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListPendingApprovalsV1401Response', 'ListPendingApprovalsV1401Response'] 
slug: /tools/sdk/powershell/accessrequestapprovals/models/list-pending-approvals-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListPendingApprovalsV1401Response', 'ListPendingApprovalsV1401Response']
---


# ListPendingApprovalsV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$ListPendingApprovalsV1401Response = Initialize-ListPendingApprovalsV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$ListPendingApprovalsV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

