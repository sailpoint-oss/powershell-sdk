---
id: jit-activation-config-ticket-item
title: JITActivationConfigTicketItem
pagination_label: JITActivationConfigTicketItem
sidebar_label: JITActivationConfigTicketItem
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'JITActivationConfigTicketItem', 'JITActivationConfigTicketItem'] 
slug: /tools/sdk/powershell/jitaccess/models/jit-activation-config-ticket-item
tags: ['SDK', 'Software Development Kit', 'JITActivationConfigTicketItem', 'JITActivationConfigTicketItem']
---


# JITActivationConfigTicketItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** |  **Enum** [  "ticket" ] | Config kind. This entry is the ticket configuration. | [required]
**Config** | [**[]JITTicketConfig**](jit-ticket-config) |  | [required]

## Examples

- Prepare the resource
```powershell
$JITActivationConfigTicketItem = Initialize-JITActivationConfigTicketItem  -Type ticket `
 -Config null
```

- Convert the resource to JSON
```powershell
$JITActivationConfigTicketItem | ConvertTo-JSON
```


[[Back to top]](#) 

