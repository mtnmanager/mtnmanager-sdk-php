# Lift

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** | Unique identifier for the lift. |
**name** | **string** | Display name of the lift. |
**slug** | **string** | URL-friendly name of the lift. |
**number** | **int** | Optional lift number. | [optional]
**lift_type** | [**\MtnManager\Model\LiftType**](LiftType.md) | Type of lift (e.g. gondola, quad). |
**high_speed** | **bool** | Whether this is a high-speed/detachable lift. |
**bubble** | **bool** | Whether the lift has a bubble/cover for weather protection. |
**heated** | **bool** | Whether the lift has heated seats. |
**capacity** | **int** | Riders per chair or cabin, if available. | [optional]
**travel_time** | **float** | Estimated travel time in minutes. | [optional]
**length_ft** | **int** | Length of the lift in feet. | [optional]
**length_m** | **int** | Length of the lift in meters. | [optional]
**vertical_rise_ft** | **int** | Vertical rise of the lift in feet. | [optional]
**vertical_rise_m** | **int** | Vertical rise of the lift in meters. | [optional]
**status** | [**\MtnManager\Model\LiftStatus**](LiftStatus.md) | Current operational status (open, closed, on_hold, or unknown). |
**wait_time_minutes** | **int** | Current estimated wait time in minutes, if available.  Always &#x60;null&#x60; when the lift is closed. | [optional]
**opens_at** | **string** | Today&#39;s opening time in 24-hour format (HH:MM), in the resort&#39;s local timezone.  Omitted when the lift has no schedule, or isn&#39;t scheduled to open today. | [optional]
**closes_at** | **string** | Today&#39;s closing time in 24-hour format (HH:MM), in the resort&#39;s local timezone.  Omitted when the lift has no schedule, or isn&#39;t scheduled to open today. | [optional]
**area_uuid** | **string** | UUID of the area this lift belongs to, if assigned. | [optional]
**area_name** | **string** | Name of the area this lift belongs to, if assigned. | [optional]
**area_display_order** | **int** | Display order of the area this lift belongs to, if assigned, for sorting purposes. | [optional]
**updated_at** | **\DateTime** | When this lift&#39;s information was last updated. |
**images** | [**\MtnManager\Model\EntityImage[]**](EntityImage.md) | Images attached to this lift, ordered for display. Each includes a  ThumbHash for rendering a blurred placeholder while the image loads. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
