# Menu

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **string** |  |
**uuid** | **string** |  |
**amenity_uuid** | **string** | The amenity serving the menu. |
**amenity_slug** | **string** |  |
**amenity_name** | **string** |  |
**kind** | [**\MtnManager\Model\MenuKind**](MenuKind.md) | &#x60;structured&#x60; (sections of items) or &#x60;pdf&#x60; (see &#x60;pdf&#x60;). |
**language** | [**\MtnManager\Model\Language**](Language.md) | The language the menu is served in: the best match for the request&#39;s  &#x60;Accept-Language&#x60; among the menu&#39;s languages, else the resort&#39;s  default language, else the menu&#39;s primary language. A field not  translated into it is given in the primary language. |
**languages** | [**\MtnManager\Model\Language[]**](Language.md) | Every language the menu is written in, primary first. |
**name** | **string** |  |
**currency** | **string** | ISO 4217 code the prices are in. |
**availability** | [**\MtnManager\Model\MenuAvailability[]**](MenuAvailability.md) | When the menu is served, in the resort&#39;s timezone; empty for whenever  the amenity is open. Days are 0-6 where 0 is Sunday; an &#x60;end&#x60; before  its &#x60;start&#x60; runs past midnight. |
**valid_from** | **string** | First day of the menu&#39;s season (&#x60;YYYY-MM-DD&#x60;), if it has one. | [optional]
**valid_until** | **string** | Last day of the menu&#39;s season (&#x60;YYYY-MM-DD&#x60;), if it has one. | [optional]
**sections** | [**\MtnManager\Model\MenuSection[]**](MenuSection.md) | A structured menu&#39;s sections, in order. Empty for a PDF menu. |
**pdf** | [**\MtnManager\Model\MenuPdf**](MenuPdf.md) | A PDF menu&#39;s file. &#x60;null&#x60; for a structured menu, or a PDF menu with no  file uploaded yet. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
