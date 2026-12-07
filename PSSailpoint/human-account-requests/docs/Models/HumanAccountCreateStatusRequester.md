---
id: human-account-create-status-requester
title: HumanAccountCreateStatusRequester
pagination_label: HumanAccountCreateStatusRequester
sidebar_label: HumanAccountCreateStatusRequester
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'HumanAccountCreateStatusRequester', 'HumanAccountCreateStatusRequester'] 
slug: /tools/sdk/powershell/humanaccountrequests/models/human-account-create-status-requester
tags: ['SDK', 'Software Development Kit', 'HumanAccountCreateStatusRequester', 'HumanAccountCreateStatusRequester']
---


# HumanAccountCreateStatusRequester

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **DtoType** |  | [optional] 
**Id** | **String** | ID of the object to which this reference applies | [optional] 
**Name** | **String** | Human-readable display name of the object to which this reference applies | [optional] 

## Examples

- Prepare the resource
```powershell
$HumanAccountCreateStatusRequester = Initialize-HumanAccountCreateStatusRequester  -Type null `
 -Id 2c91808568c529c60168cca6f90c1313 `
 -Name William Wilson
```

- Convert the resource to JSON
```powershell
$HumanAccountCreateStatusRequester | ConvertTo-JSON
```


[[Back to top]](#) 

