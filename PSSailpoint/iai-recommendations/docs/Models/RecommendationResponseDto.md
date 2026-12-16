---
id: recommendation-response-dto
title: RecommendationResponseDto
pagination_label: RecommendationResponseDto
sidebar_label: RecommendationResponseDto
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'RecommendationResponseDto', 'RecommendationResponseDto'] 
slug: /tools/sdk/powershell/iairecommendations/models/recommendation-response-dto
tags: ['SDK', 'Software Development Kit', 'RecommendationResponseDto', 'RecommendationResponseDto']
---


# RecommendationResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Responses** | [**[]RecommendationResponse**](recommendation-response) | The recommendations, one for each item of the request. | [optional] 

## Examples

- Prepare the resource
```powershell
$RecommendationResponseDto = Initialize-RecommendationResponseDto  -Responses null
```

- Convert the resource to JSON
```powershell
$RecommendationResponseDto | ConvertTo-JSON
```


[[Back to top]](#) 

