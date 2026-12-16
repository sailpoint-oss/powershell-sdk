---
id: account-all-of-owner-group
title: AccountAllOfOwnerGroup
pagination_label: AccountAllOfOwnerGroup
sidebar_label: AccountAllOfOwnerGroup
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'AccountAllOfOwnerGroup', 'AccountAllOfOwnerGroup'] 
slug: /tools/sdk/powershell/accounts/models/account-all-of-owner-group
tags: ['SDK', 'Software Development Kit', 'AccountAllOfOwnerGroup', 'AccountAllOfOwnerGroup']
---


# AccountAllOfOwnerGroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **DtoType** |  | [optional] 
**Id** | **String** | ID of the object to which this reference applies | [optional] 
**Name** | **String** | Human-readable display name of the object to which this reference applies | [optional] 

## Examples

- Prepare the resource
```powershell
$AccountAllOfOwnerGroup = Initialize-AccountAllOfOwnerGroup  -Type null `
 -Id 2c91808568c529c60168cca6f90c1313 `
 -Name William Wilson
```

- Convert the resource to JSON
```powershell
$AccountAllOfOwnerGroup | ConvertTo-JSON
```


[[Back to top]](#) 

