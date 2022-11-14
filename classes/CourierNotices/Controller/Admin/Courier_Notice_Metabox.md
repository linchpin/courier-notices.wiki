***

# Courier_Notice_Metabox

Class Courier_Notice_Metabox



* Full name: `\CourierNotices\Controller\Admin\Courier_Notice_Metabox`




## Methods


### register_actions

Register the hooks and filters

```php
public register_actions(): mixed
```











***

### add_meta_boxes

Add an option for selecting notice type

```php
public add_meta_boxes(): mixed
```











***

### meta_box

Allow for notices to be customized

```php
public meta_box(object $post): mixed
```

Set expiration on a notice
Assign a notice to a specific user in within WordPress






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$post` | **object** | The post object. |




***

### post_submitbox_misc_actions

Show select for selecting notice type

```php
public post_submitbox_misc_actions(): mixed
```











***


***
> Automatically generated from source code comments on 2022-11-14 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
