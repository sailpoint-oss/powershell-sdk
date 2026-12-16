---
id: get-active-campaigns-v1401-response
title: GetActiveCampaignsV1401Response
pagination_label: GetActiveCampaignsV1401Response
sidebar_label: GetActiveCampaignsV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetActiveCampaignsV1401Response', 'GetActiveCampaignsV1401Response'] 
slug: /tools/sdk/powershell/certificationcampaigns/models/get-active-campaigns-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetActiveCampaignsV1401Response', 'GetActiveCampaignsV1401Response']
---


# GetActiveCampaignsV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetActiveCampaignsV1401Response = Initialize-GetActiveCampaignsV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetActiveCampaignsV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

