***

# Settings_REST_Controller

Settings Endpoint



* Full name: `\CourierNotices\Controller\Settings_REST_Controller`




## Methods


### register_actions

Register all actions for status cake integration

```php
public register_actions(): mixed
```











***

### register_routes

Add routes

```php
public register_routes(): mixed
```











***

### permissions

Check request permissions

```php
public permissions(): bool
```











***

### update_settings

Update settings

```php
public update_settings(\WP_REST_Request $request): string
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **\WP_REST_Request** | The request. |




***

### get_settings

Get settings via API

```php
public get_settings(\WP_REST_Request $request): string
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **\WP_REST_Request** | The request. |




***


***
> Automatically generated from source code comments on 2022-11-03 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
