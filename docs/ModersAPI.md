# \ModersAPI

All URIs are relative to *http://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApiV1ModersDeleteCheckGet**](ModersAPI.md#ApiV1ModersDeleteCheckGet) | **Get** /api/v1/moders/delete-check | Проверка прав и данных для удаления сообщения
[**ApiV1ModersMutePreparePost**](ModersAPI.md#ApiV1ModersMutePreparePost) | **Post** /api/v1/moders/mute/prepare | Подготовка параметров мута
[**ApiV1ModersResolveTargetPost**](ModersAPI.md#ApiV1ModersResolveTargetPost) | **Post** /api/v1/moders/resolve-target | Определение целевого пользователя для модерации



## ApiV1ModersDeleteCheckGet

> BackendRoutesHandlersModerAPIResponse ApiV1ModersDeleteCheckGet(ctx).UserId(userId).ChatId(chatId).Execute()

Проверка прав и данных для удаления сообщения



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
	resp, r, err := apiClient.ModersAPI.ApiV1ModersDeleteCheckGet(context.Background()).UserId(userId).ChatId(chatId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModersAPI.ApiV1ModersDeleteCheckGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ModersDeleteCheckGet`: BackendRoutesHandlersModerAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ModersAPI.ApiV1ModersDeleteCheckGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ModersDeleteCheckGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **int32** | ID пользователя | 
 **chatId** | **int32** | ID чата | 

### Return type

[**BackendRoutesHandlersModerAPIResponse**](BackendRoutesHandlersModerAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ModersMutePreparePost

> BackendRoutesHandlersModerAPIResponse ApiV1ModersMutePreparePost(ctx).Request(request).Execute()

Подготовка параметров мута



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
	request := *openapiclient.NewBackendRoutesHandlersPrepareMuteRequest() // BackendRoutesHandlersPrepareMuteRequest | Параметры мута

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModersAPI.ApiV1ModersMutePreparePost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModersAPI.ApiV1ModersMutePreparePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ModersMutePreparePost`: BackendRoutesHandlersModerAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ModersAPI.ApiV1ModersMutePreparePost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ModersMutePreparePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersPrepareMuteRequest**](BackendRoutesHandlersPrepareMuteRequest.md) | Параметры мута | 

### Return type

[**BackendRoutesHandlersModerAPIResponse**](BackendRoutesHandlersModerAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ApiV1ModersResolveTargetPost

> BackendRoutesHandlersModerAPIResponse ApiV1ModersResolveTargetPost(ctx).Request(request).Execute()

Определение целевого пользователя для модерации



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
	request := *openapiclient.NewBackendRoutesHandlersResolveTargetRequest() // BackendRoutesHandlersResolveTargetRequest | Параметры поиска пользователя

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModersAPI.ApiV1ModersResolveTargetPost(context.Background()).Request(request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModersAPI.ApiV1ModersResolveTargetPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ApiV1ModersResolveTargetPost`: BackendRoutesHandlersModerAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `ModersAPI.ApiV1ModersResolveTargetPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiApiV1ModersResolveTargetPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**BackendRoutesHandlersResolveTargetRequest**](BackendRoutesHandlersResolveTargetRequest.md) | Параметры поиска пользователя | 

### Return type

[**BackendRoutesHandlersModerAPIResponse**](BackendRoutesHandlersModerAPIResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

