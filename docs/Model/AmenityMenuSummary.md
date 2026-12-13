# AmenityMenuSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** | The menu&#39;s uuid, as in &#x60;GET /api/v1/report/amenities/menus&#x60;. |
**name** | **string** | The menu&#39;s name in the language that best matches the request&#39;s  &#x60;Accept-Language&#x60; (chosen as for the full menu). |
**kind** | [**\MtnManager\Model\MenuKind**](MenuKind.md) | &#x60;structured&#x60; (sections of items) or &#x60;pdf&#x60;. |
**pdf_url** | **string** | A PDF menu&#39;s file, in the served language or else the menu&#39;s primary  language. &#x60;null&#x60; for a structured menu, or a PDF menu with no file yet. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
