---
id: identity-entitlements
title: IdentityEntitlements
pagination_label: IdentityEntitlements
sidebar_label: IdentityEntitlements
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'IdentityEntitlements', 'IdentityEntitlements'] 
slug: /tools/sdk/powershell/identities/models/identity-entitlements
tags: ['SDK', 'Software Development Kit', 'IdentityEntitlements', 'IdentityEntitlements']
---


# IdentityEntitlements

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** |  **Enum** [  "ENTITLEMENT" ] | DTO type. Always ENTITLEMENT. | [optional] 
**Id** | **String** | ID of the entitlement. | [optional] 
**Name** | **String** | Name of the entitlement. | [optional] 

## Examples

- Prepare the resource
```powershell
$IdentityEntitlements = Initialize-IdentityEntitlements  -Type ENTITLEMENT `
 -Id 2c918087682f9a86016839c050861ab1 `
 -Name CN=Information Access,OU=test,OU=test-service,DC=TestAD,DC=local
```

- Convert the resource to JSON
```powershell
$IdentityEntitlements | ConvertTo-JSON
```


[[Back to top]](#) 

