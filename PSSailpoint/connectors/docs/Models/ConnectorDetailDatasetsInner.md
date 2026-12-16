---
id: connector-detail-datasets-inner
title: ConnectorDetailDatasetsInner
pagination_label: ConnectorDetailDatasetsInner
sidebar_label: ConnectorDetailDatasetsInner
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'ConnectorDetailDatasetsInner', 'ConnectorDetailDatasetsInner'] 
slug: /tools/sdk/powershell/connectors/models/connector-detail-datasets-inner
tags: ['SDK', 'Software Development Kit', 'ConnectorDetailDatasetsInner', 'ConnectorDetailDatasetsInner']
---


# ConnectorDetailDatasetsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **String** | The dataset ID. | [optional] 
**Name** | **String** | The dataset name. | [optional] 
**Type** | **String** | The dataset type. | [optional] 
**DisplayAttribute** | **String** | The attribute used as the display name. | [optional] 
**IdentityAttribute** | **String** | The attribute used as the unique identity. | [optional] 
**GroupAttribute** | **String** | The attribute that holds group membership. | [optional] 
**AttributeReferences** | **map[string]AnyType** | References from attributes of this dataset to other datasets, by attribute name. | [optional] 
**Schema** | **map[string]AnyType** | The JSON schema of the dataset. | [optional] 

## Examples

- Prepare the resource
```powershell
$ConnectorDetailDatasetsInner = Initialize-ConnectorDetailDatasetsInner  -Id accounts `
 -Name Accounts `
 -Type account `
 -DisplayAttribute displayName `
 -IdentityAttribute id `
 -GroupAttribute groups `
 -AttributeReferences {"manager":"users"} `
 -Schema {"type":"object"}
```

- Convert the resource to JSON
```powershell
$ConnectorDetailDatasetsInner | ConvertTo-JSON
```


[[Back to top]](#) 

