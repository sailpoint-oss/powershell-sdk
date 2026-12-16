---
id: source-response-meta-warnings-inner
title: SourceResponseMetaWarningsInner
pagination_label: SourceResponseMetaWarningsInner
sidebar_label: SourceResponseMetaWarningsInner
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'SourceResponseMetaWarningsInner', 'SourceResponseMetaWarningsInner'] 
slug: /tools/sdk/powershell/sources/models/source-response-meta-warnings-inner
tags: ['SDK', 'Software Development Kit', 'SourceResponseMetaWarningsInner', 'SourceResponseMetaWarningsInner']
---


# SourceResponseMetaWarningsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** | Stable identifier of the warning. | [optional] 
**Type** | **String** | Type of the data that the warning is about. | [optional] 
**StatusCode** | **Int32** | HTTP-style status code of the problem. | [optional] 
**Message** | **String** | Message that explains the warning. | [optional] 

## Examples

- Prepare the resource
```powershell
$SourceResponseMetaWarningsInner = Initialize-SourceResponseMetaWarningsInner  -Id WORKGROUP_NOT_FOUND `
 -Type GOVERNANCE_GROUP `
 -StatusCode 404 `
 -Message The management workgroup was not found.
```

- Convert the resource to JSON
```powershell
$SourceResponseMetaWarningsInner | ConvertTo-JSON
```


[[Back to top]](#) 

