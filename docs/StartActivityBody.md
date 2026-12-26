# StartActivityBody

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pkg** | **str** | The package name | 
**cls** | **str** | The class name, absolute or relative to &#x60;pkg&#x60; (&#x60;.MainActivity&#x60;) | 
**action** | **str** | The Intent action. Defaults to &#x60;android.intent.action.MAIN&#x60;. | [optional] 
**uri** | **str** | The Intent data URI (i. e. https://example.com) | [optional] 
**categories** | **list[str]** |  | [optional] 
**flags** | **int** | Intent flags, or-ed with &#x60;FLAG_ACTIVITY_NEW_TASK&#x60; | [optional] 
**extras** | [**list[IntentExtra]**](IntentExtra.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

