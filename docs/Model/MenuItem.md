# MenuItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **string** |  |
**uuid** | **string** |  |
**name** | **string** |  |
**price** | **int** | Price in the currency&#39;s smallest unit (cents for USD). &#x60;null&#x60; for an  item without one (\&quot;market price\&quot;, or priced only by its variants). | [optional]
**variants** | [**\MtnManager\Model\MenuPriceVariant[]**](MenuPriceVariant.md) | Prices by size or measure. |
**dietary** | [**\MtnManager\Model\DietaryTag[]**](DietaryTag.md) | What the item is (vegetarian, gluten-free, …). |
**dietary_options** | [**\MtnManager\Model\DietaryTag[]**](DietaryTag.md) | What the item can be made on request (\&quot;vegetarian option\&quot;). Never  repeats a tag in &#x60;dietary&#x60;. |
**allergens** | [**\MtnManager\Model\Allergen[]**](Allergen.md) | Allergens the item contains: the 14 the EU requires to be declared. |
**labels** | **string[]** | Free-form badges (\&quot;Local\&quot;, \&quot;New\&quot;), in the served language. |
**image_url** | **string** | Full public URL of the item&#39;s photo, if it has one. | [optional]
**featured** | **bool** | Highlighted on the menu (a house special). |
**sold_out** | **bool** | Not available right now. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
