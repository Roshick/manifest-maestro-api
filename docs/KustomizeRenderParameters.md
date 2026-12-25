# KustomizeRenderParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ManifestInjections** | Pointer to [**[]KustomizeManifestInjection**](KustomizeManifestInjection.md) | Additional manifests materialized inside the kustomization directory before the build. | [optional] 

## Methods

### NewKustomizeRenderParameters

`func NewKustomizeRenderParameters() *KustomizeRenderParameters`

NewKustomizeRenderParameters instantiates a new KustomizeRenderParameters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKustomizeRenderParametersWithDefaults

`func NewKustomizeRenderParametersWithDefaults() *KustomizeRenderParameters`

NewKustomizeRenderParametersWithDefaults instantiates a new KustomizeRenderParameters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetManifestInjections

`func (o *KustomizeRenderParameters) GetManifestInjections() []KustomizeManifestInjection`

GetManifestInjections returns the ManifestInjections field if non-nil, zero value otherwise.

### GetManifestInjectionsOk

`func (o *KustomizeRenderParameters) GetManifestInjectionsOk() (*[]KustomizeManifestInjection, bool)`

GetManifestInjectionsOk returns a tuple with the ManifestInjections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManifestInjections

`func (o *KustomizeRenderParameters) SetManifestInjections(v []KustomizeManifestInjection)`

SetManifestInjections sets ManifestInjections field to given value.

### HasManifestInjections

`func (o *KustomizeRenderParameters) HasManifestInjections() bool`

HasManifestInjections returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


