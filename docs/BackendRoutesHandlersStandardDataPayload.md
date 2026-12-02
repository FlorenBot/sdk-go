# BackendRoutesHandlersStandardDataPayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BonusAmount** | Pointer to **int32** |  | [optional] 
**ChatTitle** | Pointer to **string** |  | [optional] 
**IsAdmin** | Pointer to **bool** |  | [optional] 
**IsCreator** | Pointer to **bool** |  | [optional] 
**IsCreatorInChat** | Pointer to **bool** |  | [optional] 
**IsOwnerOrCreator** | Pointer to **bool** |  | [optional] 
**IsVip** | Pointer to **bool** |  | [optional] 
**NewBalance** | Pointer to **float32** |  | [optional] 
**Profile** | Pointer to [**FlorenbotBackendEngineStructsUser**](FlorenbotBackendEngineStructsUser.md) |  | [optional] 
**RemainingHours** | Pointer to **float32** |  | [optional] 
**RoleDisplay** | Pointer to **string** |  | [optional] 
**RoleName** | Pointer to **string** |  | [optional] 
**RoleShort** | Pointer to **string** |  | [optional] 
**Users** | Pointer to [**[]FlorenbotBackendEngineStructsUser**](FlorenbotBackendEngineStructsUser.md) |  | [optional] 

## Methods

### NewBackendRoutesHandlersStandardDataPayload

`func NewBackendRoutesHandlersStandardDataPayload() *BackendRoutesHandlersStandardDataPayload`

NewBackendRoutesHandlersStandardDataPayload instantiates a new BackendRoutesHandlersStandardDataPayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBackendRoutesHandlersStandardDataPayloadWithDefaults

`func NewBackendRoutesHandlersStandardDataPayloadWithDefaults() *BackendRoutesHandlersStandardDataPayload`

NewBackendRoutesHandlersStandardDataPayloadWithDefaults instantiates a new BackendRoutesHandlersStandardDataPayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBonusAmount

`func (o *BackendRoutesHandlersStandardDataPayload) GetBonusAmount() int32`

GetBonusAmount returns the BonusAmount field if non-nil, zero value otherwise.

### GetBonusAmountOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetBonusAmountOk() (*int32, bool)`

GetBonusAmountOk returns a tuple with the BonusAmount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBonusAmount

`func (o *BackendRoutesHandlersStandardDataPayload) SetBonusAmount(v int32)`

SetBonusAmount sets BonusAmount field to given value.

### HasBonusAmount

`func (o *BackendRoutesHandlersStandardDataPayload) HasBonusAmount() bool`

HasBonusAmount returns a boolean if a field has been set.

### GetChatTitle

`func (o *BackendRoutesHandlersStandardDataPayload) GetChatTitle() string`

GetChatTitle returns the ChatTitle field if non-nil, zero value otherwise.

### GetChatTitleOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetChatTitleOk() (*string, bool)`

GetChatTitleOk returns a tuple with the ChatTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChatTitle

`func (o *BackendRoutesHandlersStandardDataPayload) SetChatTitle(v string)`

SetChatTitle sets ChatTitle field to given value.

### HasChatTitle

`func (o *BackendRoutesHandlersStandardDataPayload) HasChatTitle() bool`

HasChatTitle returns a boolean if a field has been set.

### GetIsAdmin

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsAdmin() bool`

GetIsAdmin returns the IsAdmin field if non-nil, zero value otherwise.

### GetIsAdminOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsAdminOk() (*bool, bool)`

GetIsAdminOk returns a tuple with the IsAdmin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAdmin

`func (o *BackendRoutesHandlersStandardDataPayload) SetIsAdmin(v bool)`

SetIsAdmin sets IsAdmin field to given value.

### HasIsAdmin

`func (o *BackendRoutesHandlersStandardDataPayload) HasIsAdmin() bool`

HasIsAdmin returns a boolean if a field has been set.

### GetIsCreator

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsCreator() bool`

GetIsCreator returns the IsCreator field if non-nil, zero value otherwise.

### GetIsCreatorOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsCreatorOk() (*bool, bool)`

GetIsCreatorOk returns a tuple with the IsCreator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsCreator

`func (o *BackendRoutesHandlersStandardDataPayload) SetIsCreator(v bool)`

SetIsCreator sets IsCreator field to given value.

### HasIsCreator

`func (o *BackendRoutesHandlersStandardDataPayload) HasIsCreator() bool`

HasIsCreator returns a boolean if a field has been set.

### GetIsCreatorInChat

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsCreatorInChat() bool`

GetIsCreatorInChat returns the IsCreatorInChat field if non-nil, zero value otherwise.

### GetIsCreatorInChatOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsCreatorInChatOk() (*bool, bool)`

GetIsCreatorInChatOk returns a tuple with the IsCreatorInChat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsCreatorInChat

`func (o *BackendRoutesHandlersStandardDataPayload) SetIsCreatorInChat(v bool)`

SetIsCreatorInChat sets IsCreatorInChat field to given value.

### HasIsCreatorInChat

`func (o *BackendRoutesHandlersStandardDataPayload) HasIsCreatorInChat() bool`

HasIsCreatorInChat returns a boolean if a field has been set.

### GetIsOwnerOrCreator

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsOwnerOrCreator() bool`

GetIsOwnerOrCreator returns the IsOwnerOrCreator field if non-nil, zero value otherwise.

### GetIsOwnerOrCreatorOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsOwnerOrCreatorOk() (*bool, bool)`

GetIsOwnerOrCreatorOk returns a tuple with the IsOwnerOrCreator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsOwnerOrCreator

`func (o *BackendRoutesHandlersStandardDataPayload) SetIsOwnerOrCreator(v bool)`

SetIsOwnerOrCreator sets IsOwnerOrCreator field to given value.

### HasIsOwnerOrCreator

`func (o *BackendRoutesHandlersStandardDataPayload) HasIsOwnerOrCreator() bool`

HasIsOwnerOrCreator returns a boolean if a field has been set.

### GetIsVip

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsVip() bool`

GetIsVip returns the IsVip field if non-nil, zero value otherwise.

### GetIsVipOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetIsVipOk() (*bool, bool)`

GetIsVipOk returns a tuple with the IsVip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsVip

`func (o *BackendRoutesHandlersStandardDataPayload) SetIsVip(v bool)`

SetIsVip sets IsVip field to given value.

### HasIsVip

`func (o *BackendRoutesHandlersStandardDataPayload) HasIsVip() bool`

HasIsVip returns a boolean if a field has been set.

### GetNewBalance

`func (o *BackendRoutesHandlersStandardDataPayload) GetNewBalance() float32`

GetNewBalance returns the NewBalance field if non-nil, zero value otherwise.

### GetNewBalanceOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetNewBalanceOk() (*float32, bool)`

GetNewBalanceOk returns a tuple with the NewBalance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewBalance

`func (o *BackendRoutesHandlersStandardDataPayload) SetNewBalance(v float32)`

SetNewBalance sets NewBalance field to given value.

### HasNewBalance

`func (o *BackendRoutesHandlersStandardDataPayload) HasNewBalance() bool`

HasNewBalance returns a boolean if a field has been set.

### GetProfile

`func (o *BackendRoutesHandlersStandardDataPayload) GetProfile() FlorenbotBackendEngineStructsUser`

GetProfile returns the Profile field if non-nil, zero value otherwise.

### GetProfileOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetProfileOk() (*FlorenbotBackendEngineStructsUser, bool)`

GetProfileOk returns a tuple with the Profile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfile

`func (o *BackendRoutesHandlersStandardDataPayload) SetProfile(v FlorenbotBackendEngineStructsUser)`

SetProfile sets Profile field to given value.

### HasProfile

`func (o *BackendRoutesHandlersStandardDataPayload) HasProfile() bool`

HasProfile returns a boolean if a field has been set.

### GetRemainingHours

`func (o *BackendRoutesHandlersStandardDataPayload) GetRemainingHours() float32`

GetRemainingHours returns the RemainingHours field if non-nil, zero value otherwise.

### GetRemainingHoursOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetRemainingHoursOk() (*float32, bool)`

GetRemainingHoursOk returns a tuple with the RemainingHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemainingHours

`func (o *BackendRoutesHandlersStandardDataPayload) SetRemainingHours(v float32)`

SetRemainingHours sets RemainingHours field to given value.

### HasRemainingHours

`func (o *BackendRoutesHandlersStandardDataPayload) HasRemainingHours() bool`

HasRemainingHours returns a boolean if a field has been set.

### GetRoleDisplay

`func (o *BackendRoutesHandlersStandardDataPayload) GetRoleDisplay() string`

GetRoleDisplay returns the RoleDisplay field if non-nil, zero value otherwise.

### GetRoleDisplayOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetRoleDisplayOk() (*string, bool)`

GetRoleDisplayOk returns a tuple with the RoleDisplay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleDisplay

`func (o *BackendRoutesHandlersStandardDataPayload) SetRoleDisplay(v string)`

SetRoleDisplay sets RoleDisplay field to given value.

### HasRoleDisplay

`func (o *BackendRoutesHandlersStandardDataPayload) HasRoleDisplay() bool`

HasRoleDisplay returns a boolean if a field has been set.

### GetRoleName

`func (o *BackendRoutesHandlersStandardDataPayload) GetRoleName() string`

GetRoleName returns the RoleName field if non-nil, zero value otherwise.

### GetRoleNameOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetRoleNameOk() (*string, bool)`

GetRoleNameOk returns a tuple with the RoleName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleName

`func (o *BackendRoutesHandlersStandardDataPayload) SetRoleName(v string)`

SetRoleName sets RoleName field to given value.

### HasRoleName

`func (o *BackendRoutesHandlersStandardDataPayload) HasRoleName() bool`

HasRoleName returns a boolean if a field has been set.

### GetRoleShort

`func (o *BackendRoutesHandlersStandardDataPayload) GetRoleShort() string`

GetRoleShort returns the RoleShort field if non-nil, zero value otherwise.

### GetRoleShortOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetRoleShortOk() (*string, bool)`

GetRoleShortOk returns a tuple with the RoleShort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleShort

`func (o *BackendRoutesHandlersStandardDataPayload) SetRoleShort(v string)`

SetRoleShort sets RoleShort field to given value.

### HasRoleShort

`func (o *BackendRoutesHandlersStandardDataPayload) HasRoleShort() bool`

HasRoleShort returns a boolean if a field has been set.

### GetUsers

`func (o *BackendRoutesHandlersStandardDataPayload) GetUsers() []FlorenbotBackendEngineStructsUser`

GetUsers returns the Users field if non-nil, zero value otherwise.

### GetUsersOk

`func (o *BackendRoutesHandlersStandardDataPayload) GetUsersOk() (*[]FlorenbotBackendEngineStructsUser, bool)`

GetUsersOk returns a tuple with the Users field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsers

`func (o *BackendRoutesHandlersStandardDataPayload) SetUsers(v []FlorenbotBackendEngineStructsUser)`

SetUsers sets Users field to given value.

### HasUsers

`func (o *BackendRoutesHandlersStandardDataPayload) HasUsers() bool`

HasUsers returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


