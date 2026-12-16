---
id: list-access-profiles-v1401-response
title: ListAccessProfilesV1401Response
pagination_label: ListAccessProfilesV1401Response
sidebar_label: ListAccessProfilesV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListAccessProfilesV1401Response', 'ListAccessProfilesV1401Response'] 
slug: /tools/sdk/powershell/accessprofiles/models/list-access-profiles-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListAccessProfilesV1401Response', 'ListAccessProfilesV1401Response']
---


# ListAccessProfilesV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$ListAccessProfilesV1401Response = Initialize-ListAccessProfilesV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$ListAccessProfilesV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

