---
id: get-access-request-recommendations-v1401-response
title: GetAccessRequestRecommendationsV1401Response
pagination_label: GetAccessRequestRecommendationsV1401Response
sidebar_label: GetAccessRequestRecommendationsV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetAccessRequestRecommendationsV1401Response', 'GetAccessRequestRecommendationsV1401Response'] 
slug: /tools/sdk/powershell/iaiaccessrequestrecommendations/models/get-access-request-recommendations-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetAccessRequestRecommendationsV1401Response', 'GetAccessRequestRecommendationsV1401Response']
---


# GetAccessRequestRecommendationsV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetAccessRequestRecommendationsV1401Response = Initialize-GetAccessRequestRecommendationsV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetAccessRequestRecommendationsV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

