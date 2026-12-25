# KustomizeRenderKustomizationActionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Manifests** | Pointer to [**[]Manifest**](Manifest.md) | The rendered Kubernetes manifests. | [optional] 

## Methods

### NewKustomizeRenderKustomizationActionResponse

`func NewKustomizeRenderKustomizationActionResponse() *KustomizeRenderKustomizationActionResponse`

NewKustomizeRenderKustomizationActionResponse instantiates a new KustomizeRenderKustomizationActionResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKustomizeRenderKustomizationActionResponseWithDefaults

`func NewKustomizeRenderKustomizationActionResponseWithDefaults() *KustomizeRenderKustomizationActionResponse`

NewKustomizeRenderKustomizationActionResponseWithDefaults instantiates a new KustomizeRenderKustomizationActionResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetManifests

`func (o *KustomizeRenderKustomizationActionResponse) GetManifests() []Manifest`

GetManifests returns the Manifests field if non-nil, zero value otherwise.

### GetManifestsOk

`func (o *KustomizeRenderKustomizationActionResponse) GetManifestsOk() (*[]Manifest, bool)`

GetManifestsOk returns a tuple with the Manifests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManifests

`func (o *KustomizeRenderKustomizationActionResponse) SetManifests(v []Manifest)`

SetManifests sets Manifests field to given value.

### HasManifests

`func (o *KustomizeRenderKustomizationActionResponse) HasManifests() bool`

HasManifests returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


