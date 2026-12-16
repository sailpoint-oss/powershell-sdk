---
id: access-request-config2-sod-config
title: AccessRequestConfig2SodConfig
pagination_label: AccessRequestConfig2SodConfig
sidebar_label: AccessRequestConfig2SodConfig
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'AccessRequestConfig2SodConfig', 'AccessRequestConfig2SodConfig'] 
slug: /tools/sdk/powershell/accessrequests/models/access-request-config2-sod-config
tags: ['SDK', 'Software Development Kit', 'AccessRequestConfig2SodConfig', 'AccessRequestConfig2SodConfig']
---


# AccessRequestConfig2SodConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BlockRequestOnISCViolations** | **Boolean** | If this is true, access requests that cause an Identity Security Cloud SoD policy violation are blocked. | [optional] [default to $false]
**BlockRequestOnARMViolations** | **Boolean** | If this is true, access requests that cause an Access Risk Management (ARM) SoD violation are blocked. | [optional] [default to $false]
**BlockRequestOnSAPGRCViolations** | **Boolean** | If this is true, access requests that cause an SAP GRC SoD violation are blocked. | [optional] [default to $false]

## Examples

- Prepare the resource
```powershell
$AccessRequestConfig2SodConfig = Initialize-AccessRequestConfig2SodConfig  -BlockRequestOnISCViolations false `
 -BlockRequestOnARMViolations false `
 -BlockRequestOnSAPGRCViolations false
```

- Convert the resource to JSON
```powershell
$AccessRequestConfig2SodConfig | ConvertTo-JSON
```


[[Back to top]](#) 

