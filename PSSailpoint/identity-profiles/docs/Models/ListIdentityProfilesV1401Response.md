---
id: list-identity-profiles-v1401-response
title: ListIdentityProfilesV1401Response
pagination_label: ListIdentityProfilesV1401Response
sidebar_label: ListIdentityProfilesV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListIdentityProfilesV1401Response', 'ListIdentityProfilesV1401Response'] 
slug: /tools/sdk/powershell/identityprofiles/models/list-identity-profiles-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListIdentityProfilesV1401Response', 'ListIdentityProfilesV1401Response']
---


# ListIdentityProfilesV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$ListIdentityProfilesV1401Response = Initialize-ListIdentityProfilesV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$ListIdentityProfilesV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

