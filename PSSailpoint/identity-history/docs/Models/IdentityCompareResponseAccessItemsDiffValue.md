---
id: identity-compare-response-access-items-diff-value
title: IdentityCompareResponseAccessItemsDiffValue
pagination_label: IdentityCompareResponseAccessItemsDiffValue
sidebar_label: IdentityCompareResponseAccessItemsDiffValue
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'IdentityCompareResponseAccessItemsDiffValue', 'IdentityCompareResponseAccessItemsDiffValue'] 
slug: /tools/sdk/powershell/identityhistory/models/identity-compare-response-access-items-diff-value
tags: ['SDK', 'Software Development Kit', 'IdentityCompareResponseAccessItemsDiffValue', 'IdentityCompareResponseAccessItemsDiffValue']
---


# IdentityCompareResponseAccessItemsDiffValue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccessAdded** | **Int32** | Number of access items of this type that were added. | [optional] 
**AccessRemoved** | **Int32** | Number of access items of this type that were removed. | [optional] 

## Examples

- Prepare the resource
```powershell
$IdentityCompareResponseAccessItemsDiffValue = Initialize-IdentityCompareResponseAccessItemsDiffValue  -AccessAdded 2 `
 -AccessRemoved 3
```

- Convert the resource to JSON
```powershell
$IdentityCompareResponseAccessItemsDiffValue | ConvertTo-JSON
```


[[Back to top]](#) 

