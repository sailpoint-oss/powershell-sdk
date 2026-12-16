---
id: sod-policy-creator-ref
title: SodPolicyCreatorRef
pagination_label: SodPolicyCreatorRef
sidebar_label: SodPolicyCreatorRef
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'SodPolicyCreatorRef', 'SodPolicyCreatorRef'] 
slug: /tools/sdk/powershell/sodpolicies/models/sod-policy-creator-ref
tags: ['SDK', 'Software Development Kit', 'SodPolicyCreatorRef', 'SodPolicyCreatorRef']
---


# SodPolicyCreatorRef

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **DtoType** |  | [optional] 
**Id** | **String** | ID of the object to which this reference applies | [optional] 
**Name** | **String** | Human-readable display name of the object to which this reference applies | [optional] 

## Examples

- Prepare the resource
```powershell
$SodPolicyCreatorRef = Initialize-SodPolicyCreatorRef  -Type null `
 -Id 2c91808568c529c60168cca6f90c1313 `
 -Name William Wilson
```

- Convert the resource to JSON
```powershell
$SodPolicyCreatorRef | ConvertTo-JSON
```


[[Back to top]](#) 

