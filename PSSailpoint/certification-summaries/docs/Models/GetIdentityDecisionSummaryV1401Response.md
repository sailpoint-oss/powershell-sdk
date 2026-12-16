---
id: get-identity-decision-summary-v1401-response
title: GetIdentityDecisionSummaryV1401Response
pagination_label: GetIdentityDecisionSummaryV1401Response
sidebar_label: GetIdentityDecisionSummaryV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetIdentityDecisionSummaryV1401Response', 'GetIdentityDecisionSummaryV1401Response'] 
slug: /tools/sdk/powershell/certificationsummaries/models/get-identity-decision-summary-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetIdentityDecisionSummaryV1401Response', 'GetIdentityDecisionSummaryV1401Response']
---


# GetIdentityDecisionSummaryV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetIdentityDecisionSummaryV1401Response = Initialize-GetIdentityDecisionSummaryV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetIdentityDecisionSummaryV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

