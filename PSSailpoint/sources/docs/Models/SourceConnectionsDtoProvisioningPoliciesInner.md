---
id: source-connections-dto-provisioning-policies-inner
title: SourceConnectionsDtoProvisioningPoliciesInner
pagination_label: SourceConnectionsDtoProvisioningPoliciesInner
sidebar_label: SourceConnectionsDtoProvisioningPoliciesInner
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'SourceConnectionsDtoProvisioningPoliciesInner', 'SourceConnectionsDtoProvisioningPoliciesInner'] 
slug: /tools/sdk/powershell/sources/models/source-connections-dto-provisioning-policies-inner
tags: ['SDK', 'Software Development Kit', 'SourceConnectionsDtoProvisioningPoliciesInner', 'SourceConnectionsDtoProvisioningPoliciesInner']
---


# SourceConnectionsDtoProvisioningPoliciesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SourceId** | **String** | ID of the source that owns the provisioning policy. | [optional] 
**SourceName** | **String** | Name of the source that owns the provisioning policy. | [optional] 
**ProvisioningPolicyName** | **String** | Name of the provisioning policy. | [optional] 
**ProvisioningPolicyUsageType** | **String** | Usage type of the provisioning policy. | [optional] 

## Examples

- Prepare the resource
```powershell
$SourceConnectionsDtoProvisioningPoliciesInner = Initialize-SourceConnectionsDtoProvisioningPoliciesInner  -SourceId 2c9180835d191a86015d28455b4a2329 `
 -SourceName Corporate Active Directory `
 -ProvisioningPolicyName Account Create Policy `
 -ProvisioningPolicyUsageType CREATE
```

- Convert the resource to JSON
```powershell
$SourceConnectionsDtoProvisioningPoliciesInner | ConvertTo-JSON
```


[[Back to top]](#) 

