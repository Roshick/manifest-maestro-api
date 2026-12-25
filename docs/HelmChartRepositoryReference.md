# HelmChartRepositoryReference

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RepositoryURL** | **string** | Base URL of the chart repository, e.g. https://charts.example.com/stable or oci://registry.example.com/charts. The host must be configured on the service. | 

## Methods

### NewHelmChartRepositoryReference

`func NewHelmChartRepositoryReference(repositoryURL string, ) *HelmChartRepositoryReference`

NewHelmChartRepositoryReference instantiates a new HelmChartRepositoryReference object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHelmChartRepositoryReferenceWithDefaults

`func NewHelmChartRepositoryReferenceWithDefaults() *HelmChartRepositoryReference`

NewHelmChartRepositoryReferenceWithDefaults instantiates a new HelmChartRepositoryReference object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRepositoryURL

`func (o *HelmChartRepositoryReference) GetRepositoryURL() string`

GetRepositoryURL returns the RepositoryURL field if non-nil, zero value otherwise.

### GetRepositoryURLOk

`func (o *HelmChartRepositoryReference) GetRepositoryURLOk() (*string, bool)`

GetRepositoryURLOk returns a tuple with the RepositoryURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositoryURL

`func (o *HelmChartRepositoryReference) SetRepositoryURL(v string)`

SetRepositoryURL sets RepositoryURL field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


