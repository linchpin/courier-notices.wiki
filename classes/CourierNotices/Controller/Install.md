***

# Install

Install Class



* Full name: `\CourierNotices\Controller\Install`



## Properties


### config

Configuration

```php
private \CourierNotices\Model\Config $config
```






***

## Methods


### __construct

Install constructor

```php
public __construct(): mixed
```











***

### register_actions

Registers hooks and filters

```php
public register_actions(): mixed
```











***

### add_capabilities

Add new capabilities to administrators.

```php
public add_capabilities(): mixed
```











***

### check_for_updates

Checks to see if we have any updates.

```php
public check_for_updates(): mixed
```











***

### insert_term_meta

Adds in our term meta for our courier types

```php
private insert_term_meta(array $term, string $class_name, string $hex_color): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$term` | **array** | The term to add meta to. |
| `$class_name` | **string** | The class name. |
| `$hex_color` | **string** | The hex color. |




***

### install

Install our default options.

```php
public install(): mixed
```











***


***
> Automatically generated from source code comments on 2022-11-03 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
