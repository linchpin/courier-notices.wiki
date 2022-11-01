***

# Shortcodes

Shortcodes Class



* Full name: `\CourierNotices\Controller\Shortcodes`




## Methods


### register_actions

Registers the shortcodes.

```php
public register_actions(): mixed
```











***

### courier_notices

Output Courier Notifications

```php
public courier_notices(array $atts = array()): false|string
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$atts` | **array** | Array of attributes. |




***

### courier_notice

Get the courier notice based on the attributes

```php
public courier_notice(array $atts, string $content = null): false|string|void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$atts` | **array** | Array of attributes. |
| `$content` | **string** | Notice content. |




***


***
> Automatically generated from source code comments on 2022-11-01 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
