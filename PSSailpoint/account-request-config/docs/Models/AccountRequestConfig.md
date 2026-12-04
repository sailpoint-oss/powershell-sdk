---
id: account-request-config
title: AccountRequestConfig
pagination_label: AccountRequestConfig
sidebar_label: AccountRequestConfig
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'AccountRequestConfig', 'AccountRequestConfig'] 
slug: /tools/sdk/powershell/accountrequestconfig/models/account-request-config
tags: ['SDK', 'Software Development Kit', 'AccountRequestConfig', 'AccountRequestConfig']
---


# AccountRequestConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowRequestForSelf** | **Boolean** | When true, a user can request a new human account for themselves. | [optional] [default to $false]
**RequestOnBehalfOfConfig** | [**AccountRequestConfigRequestOnBehalfOfConfig**](account-request-config-request-on-behalf-of-config) |  | [optional] 

## Examples

- Prepare the resource
```powershell
$AccountRequestConfig = Initialize-AccountRequestConfig  -AllowRequestForSelf false `
 -RequestOnBehalfOfConfig null
```

- Convert the resource to JSON
```powershell
$AccountRequestConfig | ConvertTo-JSON
```


[[Back to top]](#) 

