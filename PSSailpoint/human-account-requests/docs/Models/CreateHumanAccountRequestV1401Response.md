---
id: create-human-account-request-v1401-response
title: CreateHumanAccountRequestV1401Response
pagination_label: CreateHumanAccountRequestV1401Response
sidebar_label: CreateHumanAccountRequestV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'CreateHumanAccountRequestV1401Response', 'CreateHumanAccountRequestV1401Response'] 
slug: /tools/sdk/powershell/humanaccountrequests/models/create-human-account-request-v1401-response
tags: ['SDK', 'Software Development Kit', 'CreateHumanAccountRequestV1401Response', 'CreateHumanAccountRequestV1401Response']
---


# CreateHumanAccountRequestV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$CreateHumanAccountRequestV1401Response = Initialize-CreateHumanAccountRequestV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$CreateHumanAccountRequestV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

