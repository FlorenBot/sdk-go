# BackendRoutesHandlersStandardAPIResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | Pointer to **string** |  | [optional] 
**Data** | Pointer to [**BackendRoutesHandlersStandardDataPayload**](BackendRoutesHandlersStandardDataPayload.md) |  | [optional] 
**Error** | Pointer to **string** |  | [optional] 
**Ok** | Pointer to **bool** |  | [optional] 

## Methods

### NewBackendRoutesHandlersStandardAPIResponse

`func NewBackendRoutesHandlersStandardAPIResponse() *BackendRoutesHandlersStandardAPIResponse`

NewBackendRoutesHandlersStandardAPIResponse instantiates a new BackendRoutesHandlersStandardAPIResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBackendRoutesHandlersStandardAPIResponseWithDefaults

`func NewBackendRoutesHandlersStandardAPIResponseWithDefaults() *BackendRoutesHandlersStandardAPIResponse`

NewBackendRoutesHandlersStandardAPIResponseWithDefaults instantiates a new BackendRoutesHandlersStandardAPIResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *BackendRoutesHandlersStandardAPIResponse) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *BackendRoutesHandlersStandardAPIResponse) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *BackendRoutesHandlersStandardAPIResponse) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *BackendRoutesHandlersStandardAPIResponse) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetData

`func (o *BackendRoutesHandlersStandardAPIResponse) GetData() BackendRoutesHandlersStandardDataPayload`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *BackendRoutesHandlersStandardAPIResponse) GetDataOk() (*BackendRoutesHandlersStandardDataPayload, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *BackendRoutesHandlersStandardAPIResponse) SetData(v BackendRoutesHandlersStandardDataPayload)`

SetData sets Data field to given value.

### HasData

`func (o *BackendRoutesHandlersStandardAPIResponse) HasData() bool`

HasData returns a boolean if a field has been set.

### GetError

`func (o *BackendRoutesHandlersStandardAPIResponse) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *BackendRoutesHandlersStandardAPIResponse) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *BackendRoutesHandlersStandardAPIResponse) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *BackendRoutesHandlersStandardAPIResponse) HasError() bool`

HasError returns a boolean if a field has been set.

### GetOk

`func (o *BackendRoutesHandlersStandardAPIResponse) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *BackendRoutesHandlersStandardAPIResponse) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *BackendRoutesHandlersStandardAPIResponse) SetOk(v bool)`

SetOk sets Ok field to given value.

### HasOk

`func (o *BackendRoutesHandlersStandardAPIResponse) HasOk() bool`

HasOk returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


