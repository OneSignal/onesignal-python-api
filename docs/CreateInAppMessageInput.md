# CreateInAppMessageInput

The in-app message definition.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name shown in the dashboard. | 
**display_duration** | **int** | Seconds the in-app message stays on screen. `0` keeps it until dismissed. | 
**html** | **str** | The full HTML document to display. Limited to 20 distinct `data-onesignal-unique-label` values. | 
**start_time** | **str** | When the in-app message becomes eligible to display, in ISO 8601 format. Defaults to now. | [optional] 
**end_time** | **str, none_type** | When the in-app message stops displaying, in ISO 8601 format. Must not be before `start_time`. Defaults to no end. | [optional] 
**triggers** | [**[InAppMessageTriggerSet]**](InAppMessageTriggerSet.md) | Trigger sets that decide when the in-app message shows. Maximum 30. Omit or send `[]` to show on app open. | [optional] 
**redisplay_delay** | **int** | Seconds between showings to the same user. Send together with `redisplay_limit`. | [optional] 
**redisplay_limit** | **int** | Maximum re-showings per user. Send together with `redisplay_delay`. `2147483647` means unlimited. | [optional] 
**included_segment_ids** | **[str]** | UUIDs of the Segments the in-app message is shown to. Every ID must be a Segment of this app. | [optional] 
**excluded_segment_ids** | **[str]** | UUIDs of the Segments the in-app message is never shown to. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-python-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-python-api)


