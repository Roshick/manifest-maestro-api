# GitRepositoryReference

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RepositoryURL** | **string** | URL of the git repository. Only github.com is allowed, as https://github.com/&lt;owner&gt;/&lt;repo&gt;, git@github.com:&lt;owner&gt;/&lt;repo&gt; or ssh://git@github.com/&lt;owner&gt;/&lt;repo&gt;. | 
**Reference** | **string** | Git reference to check out - a branch, a tag, or a full 40-character commit hash. | 

## Methods

### NewGitRepositoryReference

`func NewGitRepositoryReference(repositoryURL string, reference string, ) *GitRepositoryReference`

NewGitRepositoryReference instantiates a new GitRepositoryReference object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGitRepositoryReferenceWithDefaults

`func NewGitRepositoryReferenceWithDefaults() *GitRepositoryReference`

NewGitRepositoryReferenceWithDefaults instantiates a new GitRepositoryReference object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRepositoryURL

`func (o *GitRepositoryReference) GetRepositoryURL() string`

GetRepositoryURL returns the RepositoryURL field if non-nil, zero value otherwise.

### GetRepositoryURLOk

`func (o *GitRepositoryReference) GetRepositoryURLOk() (*string, bool)`

GetRepositoryURLOk returns a tuple with the RepositoryURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositoryURL

`func (o *GitRepositoryReference) SetRepositoryURL(v string)`

SetRepositoryURL sets RepositoryURL field to given value.


### GetReference

`func (o *GitRepositoryReference) GetReference() string`

GetReference returns the Reference field if non-nil, zero value otherwise.

### GetReferenceOk

`func (o *GitRepositoryReference) GetReferenceOk() (*string, bool)`

GetReferenceOk returns a tuple with the Reference field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReference

`func (o *GitRepositoryReference) SetReference(v string)`

SetReference sets Reference field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


