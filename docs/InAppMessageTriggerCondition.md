# InAppMessageTriggerCondition


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | `custom` compares a trigger your app sets through the SDK. `session_time` is seconds since the current session started. `min_time_since` is seconds since the last in-app message was shown. | 
**operator** | **str** | How the trigger value is compared with `value`. | 
**id** | **str** | UUID of the condition. Returned in responses. Optional in requests. | [optional] 
**_property** | **str** | The trigger key your app sets through the SDK. Required for `custom`. Omit for the time kinds. | [optional] 
**value** | **bool, date, datetime, dict, float, int, list, str, none_type** | A string for `custom`. An integer from `1` to `2147483647` for `session_time` and `min_time_since`. Not required for `custom` with `exists` or `not_exists`. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-python-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-python-api)


