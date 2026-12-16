---
id: source-entitlement-request-config-revocation-request-config
title: SourceEntitlementRequestConfigRevocationRequestConfig
pagination_label: SourceEntitlementRequestConfigRevocationRequestConfig
sidebar_label: SourceEntitlementRequestConfigRevocationRequestConfig
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'SourceEntitlementRequestConfigRevocationRequestConfig', 'SourceEntitlementRequestConfigRevocationRequestConfig'] 
slug: /tools/sdk/powershell/sources/models/source-entitlement-request-config-revocation-request-config
tags: ['SDK', 'Software Development Kit', 'SourceEntitlementRequestConfigRevocationRequestConfig', 'SourceEntitlementRequestConfigRevocationRequestConfig']
---


# SourceEntitlementRequestConfigRevocationRequestConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApprovalSchemes** | [**[]SourceEntitlementApprovalScheme**](source-entitlement-approval-scheme) | Ordered list of approval steps for the revocation request. Empty when no approval is required. | [optional] 

## Examples

- Prepare the resource
```powershell
$SourceEntitlementRequestConfigRevocationRequestConfig = Initialize-SourceEntitlementRequestConfigRevocationRequestConfig  -ApprovalSchemes null
```

- Convert the resource to JSON
```powershell
$SourceEntitlementRequestConfigRevocationRequestConfig | ConvertTo-JSON
```


[[Back to top]](#) 

