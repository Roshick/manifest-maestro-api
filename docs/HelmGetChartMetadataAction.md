# HelmGetChartMetadataAction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Reference** | [**HelmChartReference**](HelmChartReference.md) | The chart to read the metadata from. | 

## Methods

### NewHelmGetChartMetadataAction

`func NewHelmGetChartMetadataAction(reference HelmChartReference, ) *HelmGetChartMetadataAction`

NewHelmGetChartMetadataAction instantiates a new HelmGetChartMetadataAction object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHelmGetChartMetadataActionWithDefaults

`func NewHelmGetChartMetadataActionWithDefaults() *HelmGetChartMetadataAction`

NewHelmGetChartMetadataActionWithDefaults instantiates a new HelmGetChartMetadataAction object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReference

`func (o *HelmGetChartMetadataAction) GetReference() HelmChartReference`

GetReference returns the Reference field if non-nil, zero value otherwise.

### GetReferenceOk

`func (o *HelmGetChartMetadataAction) GetReferenceOk() (*HelmChartReference, bool)`

GetReferenceOk returns a tuple with the Reference field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReference

`func (o *HelmGetChartMetadataAction) SetReference(v HelmChartReference)`

SetReference sets Reference field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


