# \ClansAPI

All URIs are relative to *http://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1ClansGet**](ClansAPI.md#ApiV1ClansGet) | **Get** /api/v1/clans | Список всех кланов
[**ApiV1ClansJoinPost**](ClansAPI.md#ApiV1ClansJoinPost) | **Post** /api/v1/clans/join | Вступление в клан по инвайт-коду
[**ApiV1ClansLeavePost**](ClansAPI.md#ApiV1ClansLeavePost) | **Post** /api/v1/clans/leave | Выход из клана
[**ApiV1ClansMeBanPost**](ClansAPI.md#ApiV1ClansMeBanPost) | **Post** /api/v1/clans/me/ban | Блокировка участника в клане
[**ApiV1ClansMeDelete**](ClansAPI.md#ApiV1ClansMeDelete) | **Delete** /api/v1/clans/me | Удаление своего клана
[**ApiV1ClansMeGet**](ClansAPI.md#ApiV1ClansMeGet) | **Get** /api/v1/clans/me | Текущий клан пользователя
[**ApiV1ClansMeInviteCodeDelete**](ClansAPI.md#ApiV1ClansMeInviteCodeDelete) | **Delete** /api/v1/clans/me/invite-code | Удаление инвайт-кода клана
[**ApiV1ClansMeInviteCodeExpireDelete**](ClansAPI.md#ApiV1ClansMeInviteCodeExpireDelete) | **Delete** /api/v1/clans/me/invite-code/expire | Удаление срока действия инвайт-кода
[**ApiV1ClansMeInviteCodeExpirePost**](ClansAPI.md#ApiV1ClansMeInviteCodeExpirePost) | **Post** /api/v1/clans/me/invite-code/expire | Установка срока действия инвайт-кода
[**ApiV1ClansMeInviteCodeGet**](ClansAPI.md#ApiV1ClansMeInviteCodeGet) | **Get** /api/v1/clans/me/invite-code | Получение инвайт-кода клана
[**ApiV1ClansMeInviteCodePost**](ClansAPI.md#ApiV1ClansMeInviteCodePost) | **Post** /api/v1/clans/me/invite-code | Создание инвайт-кода клана
[**ApiV1ClansMeInviteCodeRevokePost**](ClansAPI.md#ApiV1ClansMeInviteCodeRevokePost) | **Post** /api/v1/clans/me/invite-code/revoke | Перевыпуск инвайт-кода клана
[**ApiV1ClansMeKickPost**](ClansAPI.md#ApiV1ClansMeKickPost) | **Post** /api/v1/clans/me/kick | Исключение участника из клана
[**ApiV1ClansMeMembersGet**](ClansAPI.md#ApiV1ClansMeMembersGet) | **Get** /api/v1/clans/me/members | Участники клана
[**ApiV1ClansMeRoleGet**](ClansAPI.md#ApiV1ClansMeRoleGet) | **Get** /api/v1/clans/me/role | Роль пользователя в клане
[**ApiV1ClansPost**](ClansAPI.md#ApiV1ClansPost) | **Post** /api/v1/clans | Создание клана



## ApiV1ClansGet

> BackendRoutesHandlersClanAPIResponse ApiV1ClansGet(ctx).Execute()

Список всех кланов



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansGet`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansGetRequest struct via the builder pattern


### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansJoinPost

> BackendRoutesHandlersClanAPIResponse ApiV1ClansJoinPost(ctx).Request(request).Execute()

Вступление в клан по инвайт-коду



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
	request := *openapiclient.NewBackendRoutesHandlersClanRequest() // BackendRoutesHandlersClanRequest | Данные для вступления в клан

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansJoinPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansJoinPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansJoinPost`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansJoinPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansJoinPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md) | Данные для вступления в клан | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansLeavePost

> BackendRoutesHandlersClanAPIResponse ApiV1ClansLeavePost(ctx).Request(request).Execute()

Выход из клана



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
	request := *openapiclient.NewBackendRoutesHandlersClanRequest() // BackendRoutesHandlersClanRequest | ID пользователя

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansLeavePost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansLeavePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansLeavePost`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansLeavePost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansLeavePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md) | ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeBanPost

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeBanPost(ctx).Request(request).Execute()

Блокировка участника в клане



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
	request := *openapiclient.NewBackendRoutesHandlersClanRequest() // BackendRoutesHandlersClanRequest | Параметры блокировки участника

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeBanPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeBanPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeBanPost`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeBanPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeBanPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md) | Параметры блокировки участника | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeDelete

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeDelete(ctx).UserId(userId).Execute()

Удаление своего клана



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
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeDelete(context.Background()).UserId(userId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeDelete`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeDelete`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeGet

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeGet(ctx).UserId(userId).Execute()

Текущий клан пользователя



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
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeGet(context.Background()).UserId(userId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeGet`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeInviteCodeDelete

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeInviteCodeDelete(ctx).UserId(userId).ChatType(chatType).Execute()

Удаление инвайт-кода клана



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
	chatType := "chatType_example" // string | Тип чата (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeInviteCodeDelete(context.Background()).UserId(userId).ChatType(chatType).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeInviteCodeDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeInviteCodeDelete`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeInviteCodeDelete`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeInviteCodeDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 
 **chatType** | **string** | Тип чата | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeInviteCodeExpireDelete

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeInviteCodeExpireDelete(ctx).UserId(userId).ChatType(chatType).Execute()

Удаление срока действия инвайт-кода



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
	chatType := "chatType_example" // string | Тип чата (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeInviteCodeExpireDelete(context.Background()).UserId(userId).ChatType(chatType).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeInviteCodeExpireDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeInviteCodeExpireDelete`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeInviteCodeExpireDelete`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeInviteCodeExpireDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 
 **chatType** | **string** | Тип чата | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeInviteCodeExpirePost

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeInviteCodeExpirePost(ctx).Request(request).Execute()

Установка срока действия инвайт-кода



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
	request := *openapiclient.NewBackendRoutesHandlersClanRequest() // BackendRoutesHandlersClanRequest | Данные пользователя, тип чата и длительность

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeInviteCodeExpirePost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeInviteCodeExpirePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeInviteCodeExpirePost`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeInviteCodeExpirePost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeInviteCodeExpirePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md) | Данные пользователя, тип чата и длительность | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeInviteCodeGet

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeInviteCodeGet(ctx).UserId(userId).Execute()

Получение инвайт-кода клана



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
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeInviteCodeGet(context.Background()).UserId(userId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeInviteCodeGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeInviteCodeGet`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeInviteCodeGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeInviteCodeGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeInviteCodePost

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeInviteCodePost(ctx).Request(request).Execute()

Создание инвайт-кода клана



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
	request := *openapiclient.NewBackendRoutesHandlersClanRequest() // BackendRoutesHandlersClanRequest | Данные пользователя и тип чата

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeInviteCodePost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeInviteCodePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeInviteCodePost`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeInviteCodePost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeInviteCodePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md) | Данные пользователя и тип чата | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeInviteCodeRevokePost

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeInviteCodeRevokePost(ctx).Request(request).Execute()

Перевыпуск инвайт-кода клана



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
	request := *openapiclient.NewBackendRoutesHandlersClanRequest() // BackendRoutesHandlersClanRequest | Данные пользователя и тип чата

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeInviteCodeRevokePost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeInviteCodeRevokePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeInviteCodeRevokePost`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeInviteCodeRevokePost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeInviteCodeRevokePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md) | Данные пользователя и тип чата | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeKickPost

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeKickPost(ctx).Request(request).Execute()

Исключение участника из клана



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
	request := *openapiclient.NewBackendRoutesHandlersClanRequest() // BackendRoutesHandlersClanRequest | Параметры исключения участника

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeKickPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeKickPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeKickPost`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeKickPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeKickPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md) | Параметры исключения участника | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeMembersGet

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeMembersGet(ctx).UserId(userId).Filter(filter).Execute()

Участники клана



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
	filter := "filter_example" // string | Фильтр участников (active или noactive) (optional) (default to "active")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeMembersGet(context.Background()).UserId(userId).Filter(filter).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeMembersGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeMembersGet`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeMembersGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeMembersGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 
 **filter** | **string** | Фильтр участников (active или noactive) | [default to &quot;active&quot;]

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansMeRoleGet

> BackendRoutesHandlersClanAPIResponse ApiV1ClansMeRoleGet(ctx).UserId(userId).Execute()

Роль пользователя в клане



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
	resp, r, err := apiClient.ClansAPI.ApiV1ClansMeRoleGet(context.Background()).UserId(userId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansMeRoleGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansMeRoleGet`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansMeRoleGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansMeRoleGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ClansPost

> BackendRoutesHandlersClanAPIResponse ApiV1ClansPost(ctx).Request(request).Execute()

Создание клана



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
	request := *openapiclient.NewBackendRoutesHandlersClanRequest() // BackendRoutesHandlersClanRequest | Данные для создания клана

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ClansAPI.ApiV1ClansPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ClansAPI.ApiV1ClansPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ClansPost`: BackendRoutesHandlersClanAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ClansAPI.ApiV1ClansPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ClansPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersClanRequest**](BackendRoutesHandlersClanRequest.md) | Данные для создания клана | 

### Return type

[**BackendRoutesHandlersClanAPIResponse**](BackendRoutesHandlersClanAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

