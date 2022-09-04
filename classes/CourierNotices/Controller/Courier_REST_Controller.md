***

# Courier_REST_Controller

Class Courier_REST_Controller



* Full name: `\CourierNotices\Controller\Courier_REST_Controller`
* Parent class: [`WP_REST_Controller`](../../WP_REST_Controller.md)




## Methods


### register_actions



```php
public register_actions(): mixed
```











***

### register_routes

Register the routes for the objects of the controller.

```php
public register_routes(): mixed
```











***

### get_notice

Get a single notice

```php
public get_notice(\WP_REST_Request $request): \WP_Error|\WP_REST_Response
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **\WP_REST_Request** | Full data about the request. |




***

### dismiss_notice

Disable a notice in the front end.

```php
public dismiss_notice( $request): \WP_REST_Response
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **** | WP_REST_Request |




***

### get_dismiss_notice_permissions_check

Check if a given request has access to get items

```php
public get_dismiss_notice_permissions_check(\WP_REST_Request $request): \WP_Error|bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **\WP_REST_Request** | Full data about the request. |




***

### display_notices

Display all notices on the frontend based on our logic

```php
public display_notices(\WP_REST_Request $request): \WP_Error|\WP_REST_Response
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **\WP_REST_Request** | Full data about the request. |




***

### get_notice_permissions_check

Check if a given request has access to get items

```php
public get_notice_permissions_check(): \WP_Error|bool
```











***

### get_item_permissions_check

Check if a given request has access to get a specific item

```php
public get_item_permissions_check(\WP_REST_Request $request): \WP_Error|bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **\WP_REST_Request** | Full data about the request. |




***

### prepare_item_for_response

Prepare the item for the REST response

```php
public prepare_item_for_response(mixed $item, \WP_REST_Request $request): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** | WordPress representation of the item. |
| `$request` | **\WP_REST_Request** | Request object. |




***

### get_collection_params

Get the query params for collections

```php
public get_collection_params(): array
```











***


***
> Automatically generated from source code comments on 2022-09-04 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
