---
id: common-access-item-access
title: CommonAccessItemAccess
pagination_label: CommonAccessItemAccess
sidebar_label: CommonAccessItemAccess
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'CommonAccessItemAccess', 'CommonAccessItemAccess'] 
slug: /tools/sdk/powershell/iaicommonaccess/models/common-access-item-access
tags: ['SDK', 'Software Development Kit', 'CommonAccessItemAccess', 'CommonAccessItemAccess']
---


# CommonAccessItemAccess

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** | Common access ID | [optional] 
**Type** | **CommonAccessType** |  | [optional] 
**CommonAccessType** |  **Enum** [  "USER_LABELED",    "ROLE_DISCOVERY",    "EXISTING_NON_OUTLIER",    "EXISTING_OUTLIER",    "FUNCTIONAL_OUTLIER",    "UNSET" ] | How this access item was identified as common access. | [optional] 
**Name** | **String** | Common access name | [optional] 
**Description** | **String** | Common access description | [optional] 
**OwnerName** | **String** | Common access owner name | [optional] 
**OwnerId** | **String** | Common access owner ID | [optional] 

## Examples

- Prepare the resource
```powershell
$CommonAccessItemAccess = Initialize-CommonAccessItemAccess  -Id null `
 -Type null `
 -CommonAccessType UNSET `
 -Name null `
 -Description null `
 -OwnerName null `
 -OwnerId null
```

- Convert the resource to JSON
```powershell
$CommonAccessItemAccess | ConvertTo-JSON
```


[[Back to top]](#) 

