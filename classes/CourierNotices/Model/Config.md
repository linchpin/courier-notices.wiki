***

# Config

Config Class



* Full name: `\CourierNotices\Model\Config`



## Properties


### properties

Properties

```php
private array $properties
```






***

## Methods


### __construct

Config constructor

```php
public __construct(): mixed
```











***

### setup_plugin_config

Define our configuration settings

```php
private setup_plugin_config(): bool|mixed
```











***

### get

Config Getter

```php
public get(string $name): bool|mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | The name of the property to get. |




***

### set

Config Setter

```php
public set(string $name, mixed $value): $this
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | The name of the property to set. |
| `$value` | **mixed** | The value of the property being set. |




***

### import

Config Importer

```php
public import(array|object $var): $this|bool
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$var` | **array&#124;object** | An array or object or properties and values to set. |




***


***
> Automatically generated from source code comments on 2022-11-01 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
