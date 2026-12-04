---
id: account-request-config-request-on-behalf-of-config
title: AccountRequestConfigRequestOnBehalfOfConfig
pagination_label: AccountRequestConfigRequestOnBehalfOfConfig
sidebar_label: AccountRequestConfigRequestOnBehalfOfConfig
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'AccountRequestConfigRequestOnBehalfOfConfig', 'AccountRequestConfigRequestOnBehalfOfConfig'] 
slug: /tools/sdk/powershell/accountrequestconfig/models/account-request-config-request-on-behalf-of-config
tags: ['SDK', 'Software Development Kit', 'AccountRequestConfigRequestOnBehalfOfConfig', 'AccountRequestConfigRequestOnBehalfOfConfig']
---


# AccountRequestConfigRequestOnBehalfOfConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowRequestOnBehalfOfAnyoneByAnyone** | **Boolean** | When true, any user can request a human account for any other user. | [optional] [default to $false]
**AllowRequestOnBehalfOfEmployeeByManager** | **Boolean** | When true, a manager can request a human account for a direct report. | [optional] [default to $false]

## Examples

- Prepare the resource
```powershell
$AccountRequestConfigRequestOnBehalfOfConfig = Initialize-AccountRequestConfigRequestOnBehalfOfConfig  -AllowRequestOnBehalfOfAnyoneByAnyone false `
 -AllowRequestOnBehalfOfEmployeeByManager false
```

- Convert the resource to JSON
```powershell
$AccountRequestConfigRequestOnBehalfOfConfig | ConvertTo-JSON
```


[[Back to top]](#) 

