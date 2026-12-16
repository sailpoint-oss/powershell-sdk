---
id: entitlement-document-all-of-inheritance
title: EntitlementDocumentAllOfInheritance
pagination_label: EntitlementDocumentAllOfInheritance
sidebar_label: EntitlementDocumentAllOfInheritance
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'EntitlementDocumentAllOfInheritance', 'EntitlementDocumentAllOfInheritance'] 
slug: /tools/sdk/powershell/search/models/entitlement-document-all-of-inheritance
tags: ['SDK', 'Software Development Kit', 'EntitlementDocumentAllOfInheritance', 'EntitlementDocumentAllOfInheritance']
---


# EntitlementDocumentAllOfInheritance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ids** | **[]String** | IDs of the inherited entitlements. | [optional] 

## Examples

- Prepare the resource
```powershell
$EntitlementDocumentAllOfInheritance = Initialize-EntitlementDocumentAllOfInheritance  -Ids ["2c9180867dfe694b017e21f3d02b4f17"]
```

- Convert the resource to JSON
```powershell
$EntitlementDocumentAllOfInheritance | ConvertTo-JSON
```


[[Back to top]](#) 

