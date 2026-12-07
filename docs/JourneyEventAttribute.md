# JourneyEventAttribute


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | Event attribute key. | 
**operator** | **str** | Comparison operator. New or changed conditions can't use before or after. Older Journeys may still store and return them. | 
**value** | **str** | Value to compare against. Not required for exists and not_exists. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-python-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-python-api)


