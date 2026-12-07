---
id: jit-activation-config-notification-item
title: JITActivationConfigNotificationItem
pagination_label: JITActivationConfigNotificationItem
sidebar_label: JITActivationConfigNotificationItem
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'JITActivationConfigNotificationItem', 'JITActivationConfigNotificationItem'] 
slug: /tools/sdk/powershell/jitaccess/models/jit-activation-config-notification-item
tags: ['SDK', 'Software Development Kit', 'JITActivationConfigNotificationItem', 'JITActivationConfigNotificationItem']
---


# JITActivationConfigNotificationItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** |  **Enum** [  "notification" ] | Config kind. This entry is the notification configuration. | [required]
**Config** | [**[]JITNotificationConfig**](jit-notification-config) |  | [required]

## Examples

- Prepare the resource
```powershell
$JITActivationConfigNotificationItem = Initialize-JITActivationConfigNotificationItem  -Type notification `
 -Config null
```

- Convert the resource to JSON
```powershell
$JITActivationConfigNotificationItem | ConvertTo-JSON
```


[[Back to top]](#) 

