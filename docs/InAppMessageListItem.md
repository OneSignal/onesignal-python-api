# InAppMessageListItem

Summary of an in-app message returned by the list endpoint.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | UUID of the in-app message. | [optional] 
**app_id** | **str** | UUID of the app that owns the in-app message. | [optional] 
**name** | **str** | Name shown in the dashboard. | [optional] 
**status** | **str** | `scheduled` (enabled, before `start_time`), `active`, `complete` (past `end_time`), or `disabled` (paused or saved as a draft). | [optional] 
**enabled** | **bool** | `false` while the in-app message is paused or saved as a draft. | [optional] 
**is_active** | **bool** | `true` when the in-app message is enabled and inside its schedule. | [optional] 
**start_time** | **str** | When the in-app message becomes eligible to display. | [optional] 
**end_time** | **str, none_type** | When the in-app message stops displaying. `null` means no end. | [optional] 
**created_at** | **str** | When the in-app message was created. | [optional] 
**created_source** | **str** | `api` for in-app messages created through this API, otherwise `dashboard`. | [optional] 
**label_ids** | **[str], none_type** | Dashboard labels on the in-app message. Can be `null`. Read-only. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-python-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-python-api)


