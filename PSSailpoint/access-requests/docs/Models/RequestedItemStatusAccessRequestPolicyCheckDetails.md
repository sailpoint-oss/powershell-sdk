---
id: requested-item-status-access-request-policy-check-details
title: RequestedItemStatusAccessRequestPolicyCheckDetails
pagination_label: RequestedItemStatusAccessRequestPolicyCheckDetails
sidebar_label: RequestedItemStatusAccessRequestPolicyCheckDetails
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'RequestedItemStatusAccessRequestPolicyCheckDetails', 'RequestedItemStatusAccessRequestPolicyCheckDetails'] 
slug: /tools/sdk/powershell/accessrequests/models/requested-item-status-access-request-policy-check-details
tags: ['SDK', 'Software Development Kit', 'RequestedItemStatusAccessRequestPolicyCheckDetails', 'RequestedItemStatusAccessRequestPolicyCheckDetails']
---


# RequestedItemStatusAccessRequestPolicyCheckDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Outcome** | **String** | Outcome of the policy check. | [optional] 

## Examples

- Prepare the resource
```powershell
$RequestedItemStatusAccessRequestPolicyCheckDetails = Initialize-RequestedItemStatusAccessRequestPolicyCheckDetails  -Outcome PASSED
```

- Convert the resource to JSON
```powershell
$RequestedItemStatusAccessRequestPolicyCheckDetails | ConvertTo-JSON
```


[[Back to top]](#) 

