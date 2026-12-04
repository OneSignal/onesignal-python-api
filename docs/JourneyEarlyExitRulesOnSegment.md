# JourneyEarlyExitRulesOnSegment


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**included_segment_ids** | **[str]** | The user exits the Journey when they belong to any included segment and no excluded segments. | [optional] 
**excluded_segment_ids** | **[str]** | If the user belongs to any excluded segment, this rule does not trigger an exit. The response omits this field when the list is empty. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-python-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-python-api)


