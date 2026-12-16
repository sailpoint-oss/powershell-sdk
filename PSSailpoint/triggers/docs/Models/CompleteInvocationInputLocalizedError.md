---
id: complete-invocation-input-localized-error
title: CompleteInvocationInputLocalizedError
pagination_label: CompleteInvocationInputLocalizedError
sidebar_label: CompleteInvocationInputLocalizedError
sidebar_class_name: powershellsdk
keywords: ['powershell', 'PowerShell', 'sdk', 'CompleteInvocationInputLocalizedError', 'CompleteInvocationInputLocalizedError'] 
slug: /tools/sdk/powershell/triggers/models/complete-invocation-input-localized-error
tags: ['SDK', 'Software Development Kit', 'CompleteInvocationInputLocalizedError', 'CompleteInvocationInputLocalizedError']
---


# CompleteInvocationInputLocalizedError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Locale** | **String** | The locale for the message text, a BCP 47 language tag. | [optional] 
**LocaleOrigin** | **LocaleOrigin** |  | [optional] 
**Text** | **String** | Text of the error message in the indicated locale. | [optional] 

## Examples

- Prepare the resource
```powershell
$CompleteInvocationInputLocalizedError = Initialize-CompleteInvocationInputLocalizedError  -Locale en-US `
 -LocaleOrigin null `
 -Text request failed with status: 405
```

- Convert the resource to JSON
```powershell
$CompleteInvocationInputLocalizedError | ConvertTo-JSON
```


[[Back to top]](#) 

