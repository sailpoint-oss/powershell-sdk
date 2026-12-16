---
id: requestable-object-owner
title: RequestableObjectOwner
pagination_label: RequestableObjectOwner
sidebar_label: RequestableObjectOwner
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'RequestableObjectOwner', 'RequestableObjectOwner'] 
slug: /tools/sdk/powershell/requestableobjects/models/requestable-object-owner
tags: ['SDK', 'Software Development Kit', 'RequestableObjectOwner', 'RequestableObjectOwner']
---


# RequestableObjectOwner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **String** | The type of the owner. It is IDENTITY. When the `term` query parameter is used (results come from the search service), the type can be null. | [optional] 
**Id** | **String** | Identity ID. | [optional] 
**Name** | **String** | Identity's human-readable display name. | [optional] 
**Email** | **String** | Identity's email address. | [optional] 

## Examples

- Prepare the resource
```powershell
$RequestableObjectOwner = Initialize-RequestableObjectOwner  -Type IDENTITY `
 -Id 5168015d32f890ca15812c9180835d2e `
 -Name Alison Ferguso `
 -Email alison.ferguso@identitysoon.com
```

- Convert the resource to JSON
```powershell
$RequestableObjectOwner | ConvertTo-JSON
```


[[Back to top]](#) 

