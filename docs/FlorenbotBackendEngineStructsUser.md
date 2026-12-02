# FlorenbotBackendEngineStructsUser

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Balance** | Pointer to **float32** | Финансовые поля (float64 для простых расчетов) | [optional] 
**ClanId** | Pointer to **int32** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**Euro** | Pointer to **float32** |  | [optional] 
**FirstName** | Pointer to **string** |  | [optional] 
**FlorenCoin** | Pointer to **float32** |  | [optional] 
**Id** | Pointer to **int32** | ID типа uint64 соответствует формату Telegram ID | [optional] 
**LastBonusAt** | Pointer to **string** |  | [optional] 
**Losses** | Pointer to **int32** |  | [optional] 
**MessageCount** | Pointer to **int32** |  | [optional] 
**NegativeReputation** | Pointer to **int32** |  | [optional] 
**PositiveReputation** | Pointer to **int32** |  | [optional] 
**Promocode** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **int32** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 
**Username** | Pointer to **string** |  | [optional] 
**Vip** | Pointer to **int32** |  | [optional] 
**VipActiveAt** | Pointer to **string** | Автоматические поля времени | [optional] 
**Wins** | Pointer to **int32** |  | [optional] 

## Methods

### NewFlorenbotBackendEngineStructsUser

`func NewFlorenbotBackendEngineStructsUser() *FlorenbotBackendEngineStructsUser`

NewFlorenbotBackendEngineStructsUser instantiates a new FlorenbotBackendEngineStructsUser object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFlorenbotBackendEngineStructsUserWithDefaults

`func NewFlorenbotBackendEngineStructsUserWithDefaults() *FlorenbotBackendEngineStructsUser`

NewFlorenbotBackendEngineStructsUserWithDefaults instantiates a new FlorenbotBackendEngineStructsUser object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBalance

`func (o *FlorenbotBackendEngineStructsUser) GetBalance() float32`

GetBalance returns the Balance field if non-nil, zero value otherwise.

### GetBalanceOk

`func (o *FlorenbotBackendEngineStructsUser) GetBalanceOk() (*float32, bool)`

GetBalanceOk returns a tuple with the Balance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBalance

`func (o *FlorenbotBackendEngineStructsUser) SetBalance(v float32)`

SetBalance sets Balance field to given value.

### HasBalance

`func (o *FlorenbotBackendEngineStructsUser) HasBalance() bool`

HasBalance returns a boolean if a field has been set.

### GetClanId

`func (o *FlorenbotBackendEngineStructsUser) GetClanId() int32`

GetClanId returns the ClanId field if non-nil, zero value otherwise.

### GetClanIdOk

`func (o *FlorenbotBackendEngineStructsUser) GetClanIdOk() (*int32, bool)`

GetClanIdOk returns a tuple with the ClanId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClanId

`func (o *FlorenbotBackendEngineStructsUser) SetClanId(v int32)`

SetClanId sets ClanId field to given value.

### HasClanId

`func (o *FlorenbotBackendEngineStructsUser) HasClanId() bool`

HasClanId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *FlorenbotBackendEngineStructsUser) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *FlorenbotBackendEngineStructsUser) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *FlorenbotBackendEngineStructsUser) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *FlorenbotBackendEngineStructsUser) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetEuro

`func (o *FlorenbotBackendEngineStructsUser) GetEuro() float32`

GetEuro returns the Euro field if non-nil, zero value otherwise.

### GetEuroOk

`func (o *FlorenbotBackendEngineStructsUser) GetEuroOk() (*float32, bool)`

GetEuroOk returns a tuple with the Euro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEuro

`func (o *FlorenbotBackendEngineStructsUser) SetEuro(v float32)`

SetEuro sets Euro field to given value.

### HasEuro

`func (o *FlorenbotBackendEngineStructsUser) HasEuro() bool`

HasEuro returns a boolean if a field has been set.

### GetFirstName

`func (o *FlorenbotBackendEngineStructsUser) GetFirstName() string`

GetFirstName returns the FirstName field if non-nil, zero value otherwise.

### GetFirstNameOk

`func (o *FlorenbotBackendEngineStructsUser) GetFirstNameOk() (*string, bool)`

GetFirstNameOk returns a tuple with the FirstName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstName

`func (o *FlorenbotBackendEngineStructsUser) SetFirstName(v string)`

SetFirstName sets FirstName field to given value.

### HasFirstName

`func (o *FlorenbotBackendEngineStructsUser) HasFirstName() bool`

HasFirstName returns a boolean if a field has been set.

### GetFlorenCoin

`func (o *FlorenbotBackendEngineStructsUser) GetFlorenCoin() float32`

GetFlorenCoin returns the FlorenCoin field if non-nil, zero value otherwise.

### GetFlorenCoinOk

`func (o *FlorenbotBackendEngineStructsUser) GetFlorenCoinOk() (*float32, bool)`

GetFlorenCoinOk returns a tuple with the FlorenCoin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlorenCoin

`func (o *FlorenbotBackendEngineStructsUser) SetFlorenCoin(v float32)`

SetFlorenCoin sets FlorenCoin field to given value.

### HasFlorenCoin

`func (o *FlorenbotBackendEngineStructsUser) HasFlorenCoin() bool`

HasFlorenCoin returns a boolean if a field has been set.

### GetId

`func (o *FlorenbotBackendEngineStructsUser) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FlorenbotBackendEngineStructsUser) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FlorenbotBackendEngineStructsUser) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *FlorenbotBackendEngineStructsUser) HasId() bool`

HasId returns a boolean if a field has been set.

### GetLastBonusAt

`func (o *FlorenbotBackendEngineStructsUser) GetLastBonusAt() string`

GetLastBonusAt returns the LastBonusAt field if non-nil, zero value otherwise.

### GetLastBonusAtOk

`func (o *FlorenbotBackendEngineStructsUser) GetLastBonusAtOk() (*string, bool)`

GetLastBonusAtOk returns a tuple with the LastBonusAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastBonusAt

`func (o *FlorenbotBackendEngineStructsUser) SetLastBonusAt(v string)`

SetLastBonusAt sets LastBonusAt field to given value.

### HasLastBonusAt

`func (o *FlorenbotBackendEngineStructsUser) HasLastBonusAt() bool`

HasLastBonusAt returns a boolean if a field has been set.

### GetLosses

`func (o *FlorenbotBackendEngineStructsUser) GetLosses() int32`

GetLosses returns the Losses field if non-nil, zero value otherwise.

### GetLossesOk

`func (o *FlorenbotBackendEngineStructsUser) GetLossesOk() (*int32, bool)`

GetLossesOk returns a tuple with the Losses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLosses

`func (o *FlorenbotBackendEngineStructsUser) SetLosses(v int32)`

SetLosses sets Losses field to given value.

### HasLosses

`func (o *FlorenbotBackendEngineStructsUser) HasLosses() bool`

HasLosses returns a boolean if a field has been set.

### GetMessageCount

`func (o *FlorenbotBackendEngineStructsUser) GetMessageCount() int32`

GetMessageCount returns the MessageCount field if non-nil, zero value otherwise.

### GetMessageCountOk

`func (o *FlorenbotBackendEngineStructsUser) GetMessageCountOk() (*int32, bool)`

GetMessageCountOk returns a tuple with the MessageCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageCount

`func (o *FlorenbotBackendEngineStructsUser) SetMessageCount(v int32)`

SetMessageCount sets MessageCount field to given value.

### HasMessageCount

`func (o *FlorenbotBackendEngineStructsUser) HasMessageCount() bool`

HasMessageCount returns a boolean if a field has been set.

### GetNegativeReputation

`func (o *FlorenbotBackendEngineStructsUser) GetNegativeReputation() int32`

GetNegativeReputation returns the NegativeReputation field if non-nil, zero value otherwise.

### GetNegativeReputationOk

`func (o *FlorenbotBackendEngineStructsUser) GetNegativeReputationOk() (*int32, bool)`

GetNegativeReputationOk returns a tuple with the NegativeReputation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNegativeReputation

`func (o *FlorenbotBackendEngineStructsUser) SetNegativeReputation(v int32)`

SetNegativeReputation sets NegativeReputation field to given value.

### HasNegativeReputation

`func (o *FlorenbotBackendEngineStructsUser) HasNegativeReputation() bool`

HasNegativeReputation returns a boolean if a field has been set.

### GetPositiveReputation

`func (o *FlorenbotBackendEngineStructsUser) GetPositiveReputation() int32`

GetPositiveReputation returns the PositiveReputation field if non-nil, zero value otherwise.

### GetPositiveReputationOk

`func (o *FlorenbotBackendEngineStructsUser) GetPositiveReputationOk() (*int32, bool)`

GetPositiveReputationOk returns a tuple with the PositiveReputation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPositiveReputation

`func (o *FlorenbotBackendEngineStructsUser) SetPositiveReputation(v int32)`

SetPositiveReputation sets PositiveReputation field to given value.

### HasPositiveReputation

`func (o *FlorenbotBackendEngineStructsUser) HasPositiveReputation() bool`

HasPositiveReputation returns a boolean if a field has been set.

### GetPromocode

`func (o *FlorenbotBackendEngineStructsUser) GetPromocode() string`

GetPromocode returns the Promocode field if non-nil, zero value otherwise.

### GetPromocodeOk

`func (o *FlorenbotBackendEngineStructsUser) GetPromocodeOk() (*string, bool)`

GetPromocodeOk returns a tuple with the Promocode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromocode

`func (o *FlorenbotBackendEngineStructsUser) SetPromocode(v string)`

SetPromocode sets Promocode field to given value.

### HasPromocode

`func (o *FlorenbotBackendEngineStructsUser) HasPromocode() bool`

HasPromocode returns a boolean if a field has been set.

### GetStatus

`func (o *FlorenbotBackendEngineStructsUser) GetStatus() int32`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FlorenbotBackendEngineStructsUser) GetStatusOk() (*int32, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FlorenbotBackendEngineStructsUser) SetStatus(v int32)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *FlorenbotBackendEngineStructsUser) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *FlorenbotBackendEngineStructsUser) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *FlorenbotBackendEngineStructsUser) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *FlorenbotBackendEngineStructsUser) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *FlorenbotBackendEngineStructsUser) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetUsername

`func (o *FlorenbotBackendEngineStructsUser) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *FlorenbotBackendEngineStructsUser) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *FlorenbotBackendEngineStructsUser) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *FlorenbotBackendEngineStructsUser) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### GetVip

`func (o *FlorenbotBackendEngineStructsUser) GetVip() int32`

GetVip returns the Vip field if non-nil, zero value otherwise.

### GetVipOk

`func (o *FlorenbotBackendEngineStructsUser) GetVipOk() (*int32, bool)`

GetVipOk returns a tuple with the Vip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVip

`func (o *FlorenbotBackendEngineStructsUser) SetVip(v int32)`

SetVip sets Vip field to given value.

### HasVip

`func (o *FlorenbotBackendEngineStructsUser) HasVip() bool`

HasVip returns a boolean if a field has been set.

### GetVipActiveAt

`func (o *FlorenbotBackendEngineStructsUser) GetVipActiveAt() string`

GetVipActiveAt returns the VipActiveAt field if non-nil, zero value otherwise.

### GetVipActiveAtOk

`func (o *FlorenbotBackendEngineStructsUser) GetVipActiveAtOk() (*string, bool)`

GetVipActiveAtOk returns a tuple with the VipActiveAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVipActiveAt

`func (o *FlorenbotBackendEngineStructsUser) SetVipActiveAt(v string)`

SetVipActiveAt sets VipActiveAt field to given value.

### HasVipActiveAt

`func (o *FlorenbotBackendEngineStructsUser) HasVipActiveAt() bool`

HasVipActiveAt returns a boolean if a field has been set.

### GetWins

`func (o *FlorenbotBackendEngineStructsUser) GetWins() int32`

GetWins returns the Wins field if non-nil, zero value otherwise.

### GetWinsOk

`func (o *FlorenbotBackendEngineStructsUser) GetWinsOk() (*int32, bool)`

GetWinsOk returns a tuple with the Wins field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWins

`func (o *FlorenbotBackendEngineStructsUser) SetWins(v int32)`

SetWins sets Wins field to given value.

### HasWins

`func (o *FlorenbotBackendEngineStructsUser) HasWins() bool`

HasWins returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


