# ApiV1PromosStatsGet200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | Pointer to **string** |  | [optional] 
**Data** | Pointer to [**map[string][]BackendRoutesHandlersPromoStatItem**](array.md) |  | [optional] 
**Error** | Pointer to **string** |  | [optional] 
**Ok** | Pointer to **bool** |  | [optional] 

## Methods

### NewApiV1PromosStatsGet200Response

`func NewApiV1PromosStatsGet200Response() *ApiV1PromosStatsGet200Response`

NewApiV1PromosStatsGet200Response instantiates a new ApiV1PromosStatsGet200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiV1PromosStatsGet200ResponseWithDefaults

`func NewApiV1PromosStatsGet200ResponseWithDefaults() *ApiV1PromosStatsGet200Response`

NewApiV1PromosStatsGet200ResponseWithDefaults instantiates a new ApiV1PromosStatsGet200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *ApiV1PromosStatsGet200Response) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ApiV1PromosStatsGet200Response) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ApiV1PromosStatsGet200Response) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *ApiV1PromosStatsGet200Response) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetData

`func (o *ApiV1PromosStatsGet200Response) GetData() map[string][]BackendRoutesHandlersPromoStatItem`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ApiV1PromosStatsGet200Response) GetDataOk() (*map[string][]BackendRoutesHandlersPromoStatItem, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ApiV1PromosStatsGet200Response) SetData(v map[string][]BackendRoutesHandlersPromoStatItem)`

SetData sets Data field to given value.

### HasData

`func (o *ApiV1PromosStatsGet200Response) HasData() bool`

HasData returns a boolean if a field has been set.

### GetError

`func (o *ApiV1PromosStatsGet200Response) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ApiV1PromosStatsGet200Response) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ApiV1PromosStatsGet200Response) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *ApiV1PromosStatsGet200Response) HasError() bool`

HasError returns a boolean if a field has been set.

### GetOk

`func (o *ApiV1PromosStatsGet200Response) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *ApiV1PromosStatsGet200Response) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *ApiV1PromosStatsGet200Response) SetOk(v bool)`

SetOk sets Ok field to given value.

### HasOk

`func (o *ApiV1PromosStatsGet200Response) HasOk() bool`

HasOk returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


