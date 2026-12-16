---
id: identity-v2-source
title: IdentityV2Source
pagination_label: IdentityV2Source
sidebar_label: IdentityV2Source
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'IdentityV2Source', 'IdentityV2Source'] 
slug: /tools/sdk/powershell/identities/models/identity-v2-source
tags: ['SDK', 'Software Development Kit', 'IdentityV2Source', 'IdentityV2Source']
---


# IdentityV2Source

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** | ID of the source. | [optional] 
**Name** | **String** | Display name of the source. | [optional] 

## Examples

- Prepare the resource
```powershell
$IdentityV2Source = Initialize-IdentityV2Source  -Id 2c91808b6e9e6fb8016eec1a2b6f7b5f `
 -Name ODS-HR-Employees
```

- Convert the resource to JSON
```powershell
$IdentityV2Source | ConvertTo-JSON
```


[[Back to top]](#) 

