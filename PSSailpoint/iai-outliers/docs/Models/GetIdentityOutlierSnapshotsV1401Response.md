---
id: get-identity-outlier-snapshots-v1401-response
title: GetIdentityOutlierSnapshotsV1401Response
pagination_label: GetIdentityOutlierSnapshotsV1401Response
sidebar_label: GetIdentityOutlierSnapshotsV1401Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'GetIdentityOutlierSnapshotsV1401Response', 'GetIdentityOutlierSnapshotsV1401Response'] 
slug: /tools/sdk/powershell/iaioutliers/models/get-identity-outlier-snapshots-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetIdentityOutlierSnapshotsV1401Response', 'GetIdentityOutlierSnapshotsV1401Response']
---


# GetIdentityOutlierSnapshotsV1401Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarError** | **AnyType** | A message describing the error | [optional] 
**ErrorDescription** | **String** | A longer description of the error, returned by some services. | [optional] 

## Examples

- Prepare the resource
```powershell
$GetIdentityOutlierSnapshotsV1401Response = Initialize-GetIdentityOutlierSnapshotsV1401Response  -VarError JWT validation failed: JWT is expired `
 -ErrorDescription Full authentication is required to access this resource
```

- Convert the resource to JSON
```powershell
$GetIdentityOutlierSnapshotsV1401Response | ConvertTo-JSON
```


[[Back to top]](#) 

