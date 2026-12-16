---
id: create-potential-role-provision-request-v1409-response
title: CreatePotentialRoleProvisionRequestV1409Response
pagination_label: CreatePotentialRoleProvisionRequestV1409Response
sidebar_label: CreatePotentialRoleProvisionRequestV1409Response
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'CreatePotentialRoleProvisionRequestV1409Response', 'CreatePotentialRoleProvisionRequestV1409Response'] 
slug: /tools/sdk/powershell/iairolemining/models/create-potential-role-provision-request-v1409-response
tags: ['SDK', 'Software Development Kit', 'CreatePotentialRoleProvisionRequestV1409Response', 'CreatePotentialRoleProvisionRequestV1409Response']
---


# CreatePotentialRoleProvisionRequestV1409Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ErrorMessage** | **String** | The reason for the conflict. | [optional] 

## Examples

- Prepare the resource
```powershell
$CreatePotentialRoleProvisionRequestV1409Response = Initialize-CreatePotentialRoleProvisionRequestV1409Response  -ErrorMessage Role name: Finance Role resulted in conflict with existing role/access profile
```

- Convert the resource to JSON
```powershell
$CreatePotentialRoleProvisionRequestV1409Response | ConvertTo-JSON
```


[[Back to top]](#) 

