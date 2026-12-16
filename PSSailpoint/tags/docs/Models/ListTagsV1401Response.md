---
id: list-tags-v1401-response
title: ListTagsV1401Response
pagination_label: ListTagsV1401Response
sidebar_label: ListTagsV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListTagsV1401Response', 'ListTagsV1401Response'] 
slug: /tools/sdk/powershell/tags/models/list-tags-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListTagsV1401Response', 'ListTagsV1401Response']
---


# ListTagsV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$ListTagsV1401Response = Initialize-ListTagsV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$ListTagsV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

