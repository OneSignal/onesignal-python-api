# UpdateInAppMessageInput

The in-app message definition. An update replaces the whole in-app message: `html`, `start_time`, `end_time`, and `triggers` are required on every request.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name shown in the dashboard. | 
**display_duration** | **int** | Seconds the in-app message stays on screen. `0` keeps it until dismissed. | 
**html** | **str** | The full HTML document to display. Stored as a new version on every update, so it is required even when unchanged. Limited to 20 distinct `data-onesignal-unique-label` values. | 
**start_time** | **str** | When the in-app message becomes eligible to display, in ISO 8601 format. Send the stored value back to keep it. | 
**end_time** | **str, none_type** | When the in-app message stops displaying, in ISO 8601 format. Must not be before `start_time`. The key is required. Send the stored value to keep it, or `null` for no end. | 
**triggers** | [**[InAppMessageTriggerSet]**](InAppMessageTriggerSet.md) | Trigger sets that decide when the in-app message shows. Maximum 30. The key is required. Send the stored sets to keep them, or `[]` to show on app open. | 
**redisplay_delay** | **int, none_type** | Seconds between showings to the same user. Send together with `redisplay_limit`. Omit both to keep the stored pair. Send both as `null` to show the in-app message once. | [optional] 
**redisplay_limit** | **int, none_type** | Maximum re-showings per user. Send together with `redisplay_delay`. `2147483647` means unlimited. | [optional] 
**included_segment_ids** | **[str]** | UUIDs of the Segments the in-app message is shown to. Every ID must be a Segment of this app. Omit to keep the stored list. Send `[]` to clear it. | [optional] 
**excluded_segment_ids** | **[str]** | UUIDs of the Segments the in-app message is never shown to. Omit to keep the stored list. Send `[]` to clear it. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-python-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-python-api)


