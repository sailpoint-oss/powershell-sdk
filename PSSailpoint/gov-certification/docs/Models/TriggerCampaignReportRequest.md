---
id: trigger-campaign-report-request
title: TriggerCampaignReportRequest
pagination_label: TriggerCampaignReportRequest
sidebar_label: TriggerCampaignReportRequest
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'TriggerCampaignReportRequest', 'TriggerCampaignReportRequest'] 
slug: /tools/sdk/powershell/govcertification/models/trigger-campaign-report-request
tags: ['SDK', 'Software Development Kit', 'TriggerCampaignReportRequest', 'TriggerCampaignReportRequest']
---


# TriggerCampaignReportRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **CampaignReportType** |  | [required]
**Format** | **CampaignReportFormat** |  | [required]
**Name** | **String** | The name of the report, at most 400 characters. The name is converted into a single file name component: any character other than an ASCII letter, a digit, a space or one of `.`, `_`, `-`, `(` and `)` becomes `_`. Leading characters that are not letters or digits are removed, and a name with no letter or digit left is rejected. The final name will include a timestamp and the appropriate extension based on the format value. | [required]

## Examples

- Prepare the resource
```powershell
$TriggerCampaignReportRequest = Initialize-TriggerCampaignReportRequest  -Type null `
 -Format null `
 -Name My Campaign Report
```

- Convert the resource to JSON
```powershell
$TriggerCampaignReportRequest | ConvertTo-JSON
```


[[Back to top]](#) 

