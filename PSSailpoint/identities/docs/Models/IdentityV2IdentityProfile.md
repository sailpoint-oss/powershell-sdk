---
id: identity-v2-identity-profile
title: IdentityV2IdentityProfile
pagination_label: IdentityV2IdentityProfile
sidebar_label: IdentityV2IdentityProfile
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'IdentityV2IdentityProfile', 'IdentityV2IdentityProfile'] 
slug: /tools/sdk/powershell/identities/models/identity-v2-identity-profile
tags: ['SDK', 'Software Development Kit', 'IdentityV2IdentityProfile', 'IdentityV2IdentityProfile']
---


# IdentityV2IdentityProfile

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** | ID of the identity profile. | [optional] 
**Name** | **String** | Name of the identity profile. | [optional] 

## Examples

- Prepare the resource
```powershell
$IdentityV2IdentityProfile = Initialize-IdentityV2IdentityProfile  -Id 3bc8ad26b8664945866b31339d1ff7d2 `
 -Name HR Employees
```

- Convert the resource to JSON
```powershell
$IdentityV2IdentityProfile | ConvertTo-JSON
```


[[Back to top]](#) 

