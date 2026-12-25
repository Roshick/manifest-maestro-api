# HelmChartRepositoryChartReference

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RepositoryURL** | **string** | Base URL of the chart repository, e.g. https://charts.example.com/stable or oci://registry.example.com/charts. The host must be configured on the service. | 
**ChartName** | **string** | Name of the chart within the repository. | 
**ChartVersion** | Pointer to **string** | Version of the chart. Defaults to the newest version in the repository index. | [optional] 

## Methods

### NewHelmChartRepositoryChartReference

`func NewHelmChartRepositoryChartReference(repositoryURL string, chartName string, ) *HelmChartRepositoryChartReference`

NewHelmChartRepositoryChartReference instantiates a new HelmChartRepositoryChartReference object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHelmChartRepositoryChartReferenceWithDefaults

`func NewHelmChartRepositoryChartReferenceWithDefaults() *HelmChartRepositoryChartReference`

NewHelmChartRepositoryChartReferenceWithDefaults instantiates a new HelmChartRepositoryChartReference object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRepositoryURL

`func (o *HelmChartRepositoryChartReference) GetRepositoryURL() string`

GetRepositoryURL returns the RepositoryURL field if non-nil, zero value otherwise.

### GetRepositoryURLOk

`func (o *HelmChartRepositoryChartReference) GetRepositoryURLOk() (*string, bool)`

GetRepositoryURLOk returns a tuple with the RepositoryURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositoryURL

`func (o *HelmChartRepositoryChartReference) SetRepositoryURL(v string)`

SetRepositoryURL sets RepositoryURL field to given value.


### GetChartName

`func (o *HelmChartRepositoryChartReference) GetChartName() string`

GetChartName returns the ChartName field if non-nil, zero value otherwise.

### GetChartNameOk

`func (o *HelmChartRepositoryChartReference) GetChartNameOk() (*string, bool)`

GetChartNameOk returns a tuple with the ChartName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChartName

`func (o *HelmChartRepositoryChartReference) SetChartName(v string)`

SetChartName sets ChartName field to given value.


### GetChartVersion

`func (o *HelmChartRepositoryChartReference) GetChartVersion() string`

GetChartVersion returns the ChartVersion field if non-nil, zero value otherwise.

### GetChartVersionOk

`func (o *HelmChartRepositoryChartReference) GetChartVersionOk() (*string, bool)`

GetChartVersionOk returns a tuple with the ChartVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChartVersion

`func (o *HelmChartRepositoryChartReference) SetChartVersion(v string)`

SetChartVersion sets ChartVersion field to given value.

### HasChartVersion

`func (o *HelmChartRepositoryChartReference) HasChartVersion() bool`

HasChartVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


