# LiftCalendarEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** | Lift UUID. |
**name** | **string** | Lift name. |
**number** | **int** | Optional lift number. | [optional]
**lift_type** | [**\MtnManager\Model\LiftType**](LiftType.md) | Type of lift. |
**opens_at** | **string** | Opening time in 24-hour format (HH:MM), in resort&#39;s local timezone.  &#x60;null&#x60; if this lift is closed on this day. | [optional]
**closes_at** | **string** | Closing time in 24-hour format (HH:MM), in resort&#39;s local timezone.  &#x60;null&#x60; if this lift is closed on this day. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
