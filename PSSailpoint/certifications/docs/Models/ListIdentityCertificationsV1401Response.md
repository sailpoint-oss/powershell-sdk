---
id: list-identity-certifications-v1401-response
title: ListIdentityCertificationsV1401Response
pagination_label: ListIdentityCertificationsV1401Response
sidebar_label: ListIdentityCertificationsV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ListIdentityCertificationsV1401Response', 'ListIdentityCertificationsV1401Response'] 
slug: /tools/sdk/powershell/certifications/models/list-identity-certifications-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListIdentityCertificationsV1401Response', 'ListIdentityCertificationsV1401Response']
---


# ListIdentityCertificationsV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$ListIdentityCertificationsV1401Response = Initialize-ListIdentityCertificationsV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$ListIdentityCertificationsV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

