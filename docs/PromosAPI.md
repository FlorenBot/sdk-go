# \PromosAPI

All URIs are relative to *http://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1PromosActivatePost**](PromosAPI.md#ApiV1PromosActivatePost) | **Post** /api/v1/promos/activate | Активация промокода
[**ApiV1PromosCodeDelete**](PromosAPI.md#ApiV1PromosCodeDelete) | **Delete** /api/v1/promos/{code} | Удаление промокода
[**ApiV1PromosCodeExpireDelete**](PromosAPI.md#ApiV1PromosCodeExpireDelete) | **Delete** /api/v1/promos/{code}/expire | Удаление срока действия промокода
[**ApiV1PromosCodeExpirePost**](PromosAPI.md#ApiV1PromosCodeExpirePost) | **Post** /api/v1/promos/{code}/expire | Установка срока действия промокода
[**ApiV1PromosCodePatch**](PromosAPI.md#ApiV1PromosCodePatch) | **Patch** /api/v1/promos/{code} | Редактирование промокода
[**ApiV1PromosGet**](PromosAPI.md#ApiV1PromosGet) | **Get** /api/v1/promos | Список промокодов пользователя
[**ApiV1PromosPost**](PromosAPI.md#ApiV1PromosPost) | **Post** /api/v1/promos | Создание промокода
[**ApiV1PromosStatsGet**](PromosAPI.md#ApiV1PromosStatsGet) | **Get** /api/v1/promos/stats | Статистика по промокодам



## ApiV1PromosActivatePost

> BackendRoutesHandlersPromoAPIResponse ApiV1PromosActivatePost(ctx).Request(request).Execute()

Активация промокода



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
	request := *openapiclient.NewBackendRoutesHandlersPromoRequest() // BackendRoutesHandlersPromoRequest | Данные для активации промокода

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PromosAPI.ApiV1PromosActivatePost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PromosAPI.ApiV1PromosActivatePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1PromosActivatePost`: BackendRoutesHandlersPromoAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `PromosAPI.ApiV1PromosActivatePost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1PromosActivatePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersPromoRequest**](BackendRoutesHandlersPromoRequest.md) | Данные для активации промокода | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1PromosCodeDelete

> BackendRoutesHandlersPromoAPIResponse ApiV1PromosCodeDelete(ctx, code).UserId(userId).ChatId(chatId).Execute()

Удаление промокода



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
	code := "code_example" // string | Код промокода
	userId := int32(56) // int32 | ID пользователя
	chatId := int32(56) // int32 | ID чата (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PromosAPI.ApiV1PromosCodeDelete(context.Background(), code).UserId(userId).ChatId(chatId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PromosAPI.ApiV1PromosCodeDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1PromosCodeDelete`: BackendRoutesHandlersPromoAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `PromosAPI.ApiV1PromosCodeDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**code** | **string** | Код промокода | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1PromosCodeDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **userId** | **int32** | ID пользователя | 
 **chatId** | **int32** | ID чата | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1PromosCodeExpireDelete

> BackendRoutesHandlersPromoAPIResponse ApiV1PromosCodeExpireDelete(ctx, code).UserId(userId).Execute()

Удаление срока действия промокода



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
	code := "code_example" // string | Код промокода
	userId := int32(56) // int32 | ID пользователя

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PromosAPI.ApiV1PromosCodeExpireDelete(context.Background(), code).UserId(userId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PromosAPI.ApiV1PromosCodeExpireDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1PromosCodeExpireDelete`: BackendRoutesHandlersPromoAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `PromosAPI.ApiV1PromosCodeExpireDelete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**code** | **string** | Код промокода | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1PromosCodeExpireDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **userId** | **int32** | ID пользователя | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1PromosCodeExpirePost

> BackendRoutesHandlersPromoAPIResponse ApiV1PromosCodeExpirePost(ctx, code).Request(request).Execute()

Установка срока действия промокода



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
	code := "code_example" // string | Код промокода
	request := *openapiclient.NewBackendRoutesHandlersPromoRequest() // BackendRoutesHandlersPromoRequest | Длительность действия промокода

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PromosAPI.ApiV1PromosCodeExpirePost(context.Background(), code).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PromosAPI.ApiV1PromosCodeExpirePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1PromosCodeExpirePost`: BackendRoutesHandlersPromoAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `PromosAPI.ApiV1PromosCodeExpirePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**code** | **string** | Код промокода | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1PromosCodeExpirePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **request** | [**BackendRoutesHandlersPromoRequest**](BackendRoutesHandlersPromoRequest.md) | Длительность действия промокода | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1PromosCodePatch

> BackendRoutesHandlersPromoAPIResponse ApiV1PromosCodePatch(ctx, code).Request(request).Execute()

Редактирование промокода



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
	code := "code_example" // string | Код промокода
	request := *openapiclient.NewBackendRoutesHandlersPromoRequest() // BackendRoutesHandlersPromoRequest | Новые параметры промокода

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PromosAPI.ApiV1PromosCodePatch(context.Background(), code).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PromosAPI.ApiV1PromosCodePatch``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1PromosCodePatch`: BackendRoutesHandlersPromoAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `PromosAPI.ApiV1PromosCodePatch`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**code** | **string** | Код промокода | 

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1PromosCodePatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **request** | [**BackendRoutesHandlersPromoRequest**](BackendRoutesHandlersPromoRequest.md) | Новые параметры промокода | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1PromosGet

> BackendRoutesHandlersPromoAPIResponse ApiV1PromosGet(ctx).UserId(userId).Execute()

Список промокодов пользователя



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
	resp, r, err := apiClient.PromosAPI.ApiV1PromosGet(context.Background()).UserId(userId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PromosAPI.ApiV1PromosGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1PromosGet`: BackendRoutesHandlersPromoAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `PromosAPI.ApiV1PromosGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1PromosGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1PromosPost

> BackendRoutesHandlersPromoAPIResponse ApiV1PromosPost(ctx).Request(request).Execute()

Создание промокода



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
	request := *openapiclient.NewBackendRoutesHandlersPromoRequest() // BackendRoutesHandlersPromoRequest | Данные для создания промокода

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PromosAPI.ApiV1PromosPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PromosAPI.ApiV1PromosPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1PromosPost`: BackendRoutesHandlersPromoAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `PromosAPI.ApiV1PromosPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1PromosPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersPromoRequest**](BackendRoutesHandlersPromoRequest.md) | Данные для создания промокода | 

### Return type

[**BackendRoutesHandlersPromoAPIResponse**](BackendRoutesHandlersPromoAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1PromosStatsGet

> ApiV1PromosStatsGet200Response ApiV1PromosStatsGet(ctx).Execute()

Статистика по промокодам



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
	resp, r, err := apiClient.PromosAPI.ApiV1PromosStatsGet(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PromosAPI.ApiV1PromosStatsGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1PromosStatsGet`: ApiV1PromosStatsGet200Response
	fmt.Fprintf(os.Stdout, "Response from `PromosAPI.ApiV1PromosStatsGet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiApiV1PromosStatsGetRequest struct via the builder pattern


### Return type

[**ApiV1PromosStatsGet200Response**](ApiV1PromosStatsGet200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

