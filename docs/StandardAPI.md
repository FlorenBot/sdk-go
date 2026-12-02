# \StandardAPI

All URIs are relative to *http://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1StandardBalanceGet**](StandardAPI.md#ApiV1StandardBalanceGet) | **Get** /api/v1/standard/balance | Баланс пользователя
[**ApiV1StandardBonusPost**](StandardAPI.md#ApiV1StandardBonusPost) | **Post** /api/v1/standard/bonus | Ежедневный бонус
[**ApiV1StandardHelpContextGet**](StandardAPI.md#ApiV1StandardHelpContextGet) | **Get** /api/v1/standard/help-context | Контекст ролей для /help
[**ApiV1StandardProfileGet**](StandardAPI.md#ApiV1StandardProfileGet) | **Get** /api/v1/standard/profile | Профиль пользователя
[**ApiV1StandardProfileInitPost**](StandardAPI.md#ApiV1StandardProfileInitPost) | **Post** /api/v1/standard/profile/init | Инициализация профиля в ЛС
[**ApiV1StandardStartGroupPost**](StandardAPI.md#ApiV1StandardStartGroupPost) | **Post** /api/v1/standard/start/group | Регистрация группового чата
[**ApiV1StandardTopBalanceGet**](StandardAPI.md#ApiV1StandardTopBalanceGet) | **Get** /api/v1/standard/top/balance | Топ по балансу
[**ApiV1StandardTopMessagesGet**](StandardAPI.md#ApiV1StandardTopMessagesGet) | **Get** /api/v1/standard/top/messages | Топ по сообщениям
[**ApiV1StandardVipPost**](StandardAPI.md#ApiV1StandardVipPost) | **Post** /api/v1/standard/vip | Выдача или проверка VIP-статуса



## ApiV1StandardBalanceGet

> BackendRoutesHandlersStandardAPIResponse ApiV1StandardBalanceGet(ctx).UserId(userId).Execute()

Баланс пользователя



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/florenbotsdk"
)

func main() {
	userId := int32(56) // int32 | ID пользователя

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.StandardAPI.ApiV1StandardBalanceGet(context.Background()).UserId(userId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `StandardAPI.ApiV1StandardBalanceGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1StandardBalanceGet`: BackendRoutesHandlersStandardAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `StandardAPI.ApiV1StandardBalanceGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1StandardBalanceGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1StandardBonusPost

> BackendRoutesHandlersStandardAPIResponse ApiV1StandardBonusPost(ctx).Request(request).Execute()

Ежедневный бонус



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/florenbotsdk"
)

func main() {
	request := *openapiclient.NewBackendRoutesHandlersBonusRequest() // BackendRoutesHandlersBonusRequest | Данные пользователя

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.StandardAPI.ApiV1StandardBonusPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `StandardAPI.ApiV1StandardBonusPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1StandardBonusPost`: BackendRoutesHandlersStandardAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `StandardAPI.ApiV1StandardBonusPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1StandardBonusPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersBonusRequest**](BackendRoutesHandlersBonusRequest.md) | Данные пользователя | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1StandardHelpContextGet

> BackendRoutesHandlersStandardAPIResponse ApiV1StandardHelpContextGet(ctx).UserId(userId).ChatId(chatId).Execute()

Контекст ролей для /help



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/florenbotsdk"
)

func main() {
	userId := int32(56) // int32 | ID пользователя
	chatId := int32(56) // int32 | ID чата

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.StandardAPI.ApiV1StandardHelpContextGet(context.Background()).UserId(userId).ChatId(chatId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `StandardAPI.ApiV1StandardHelpContextGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1StandardHelpContextGet`: BackendRoutesHandlersStandardAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `StandardAPI.ApiV1StandardHelpContextGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1StandardHelpContextGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 
 **chatId** | **int32** | ID чата | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1StandardProfileGet

> BackendRoutesHandlersStandardAPIResponse ApiV1StandardProfileGet(ctx).UserId(userId).ChatId(chatId).ChatType(chatType).Username(username).FirstName(firstName).Execute()

Профиль пользователя



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/florenbotsdk"
)

func main() {
	userId := int32(56) // int32 | ID пользователя
	chatId := int32(56) // int32 | ID чата (optional)
	chatType := "chatType_example" // string | Тип чата (optional)
	username := "username_example" // string | Username пользователя (optional)
	firstName := "firstName_example" // string | Имя пользователя (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.StandardAPI.ApiV1StandardProfileGet(context.Background()).UserId(userId).ChatId(chatId).ChatType(chatType).Username(username).FirstName(firstName).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `StandardAPI.ApiV1StandardProfileGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1StandardProfileGet`: BackendRoutesHandlersStandardAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `StandardAPI.ApiV1StandardProfileGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1StandardProfileGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 
 **chatId** | **int32** | ID чата | 
 **chatType** | **string** | Тип чата | 
 **username** | **string** | Username пользователя | 
 **firstName** | **string** | Имя пользователя | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1StandardProfileInitPost

> BackendRoutesHandlersStandardAPIResponse ApiV1StandardProfileInitPost(ctx).Request(request).Execute()

Инициализация профиля в ЛС



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/florenbotsdk"
)

func main() {
	request := *openapiclient.NewBackendRoutesHandlersProfileInitRequest() // BackendRoutesHandlersProfileInitRequest | Данные пользователя

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.StandardAPI.ApiV1StandardProfileInitPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `StandardAPI.ApiV1StandardProfileInitPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1StandardProfileInitPost`: BackendRoutesHandlersStandardAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `StandardAPI.ApiV1StandardProfileInitPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1StandardProfileInitPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersProfileInitRequest**](BackendRoutesHandlersProfileInitRequest.md) | Данные пользователя | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1StandardStartGroupPost

> BackendRoutesHandlersStandardAPIResponse ApiV1StandardStartGroupPost(ctx).Request(request).Execute()

Регистрация группового чата



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/florenbotsdk"
)

func main() {
	request := *openapiclient.NewBackendRoutesHandlersStartGroupRequest() // BackendRoutesHandlersStartGroupRequest | Данные пользователя и чата

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.StandardAPI.ApiV1StandardStartGroupPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `StandardAPI.ApiV1StandardStartGroupPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1StandardStartGroupPost`: BackendRoutesHandlersStandardAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `StandardAPI.ApiV1StandardStartGroupPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1StandardStartGroupPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersStartGroupRequest**](BackendRoutesHandlersStartGroupRequest.md) | Данные пользователя и чата | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1StandardTopBalanceGet

> BackendRoutesHandlersStandardAPIResponse ApiV1StandardTopBalanceGet(ctx).Limit(limit).Execute()

Топ по балансу



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/florenbotsdk"
)

func main() {
	limit := int32(56) // int32 | Лимит записей (optional) (default to 10)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.StandardAPI.ApiV1StandardTopBalanceGet(context.Background()).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `StandardAPI.ApiV1StandardTopBalanceGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1StandardTopBalanceGet`: BackendRoutesHandlersStandardAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `StandardAPI.ApiV1StandardTopBalanceGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1StandardTopBalanceGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int32** | Лимит записей | [default to 10]

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1StandardTopMessagesGet

> BackendRoutesHandlersStandardAPIResponse ApiV1StandardTopMessagesGet(ctx).Limit(limit).Execute()

Топ по сообщениям



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/florenbotsdk"
)

func main() {
	limit := int32(56) // int32 | Лимит записей (optional) (default to 10)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.StandardAPI.ApiV1StandardTopMessagesGet(context.Background()).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `StandardAPI.ApiV1StandardTopMessagesGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1StandardTopMessagesGet`: BackendRoutesHandlersStandardAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `StandardAPI.ApiV1StandardTopMessagesGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1StandardTopMessagesGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int32** | Лимит записей | [default to 10]

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1StandardVipPost

> BackendRoutesHandlersStandardAPIResponse ApiV1StandardVipPost(ctx).Request(request).Execute()

Выдача или проверка VIP-статуса



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/florenbotsdk"
)

func main() {
	request := *openapiclient.NewBackendRoutesHandlersVipRequest() // BackendRoutesHandlersVipRequest | ID пользователя

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.StandardAPI.ApiV1StandardVipPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `StandardAPI.ApiV1StandardVipPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1StandardVipPost`: BackendRoutesHandlersStandardAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `StandardAPI.ApiV1StandardVipPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1StandardVipPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersVipRequest**](BackendRoutesHandlersVipRequest.md) | ID пользователя | 

### Return type

[**BackendRoutesHandlersStandardAPIResponse**](BackendRoutesHandlersStandardAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

