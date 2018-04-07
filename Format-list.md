### Bold

```php
$boldStyle = \Vtiful\Kernel\Format::bold($resourceHandle);
```
### Italic

```php
$boldStyle = \Vtiful\Kernel\Format::italic($resourceHandle);
```
### Underline

##### Grammar

```php
underline(resource $resourchHandle, Format::const style)
```

##### Examples

```php
$boldStyle = \Vtiful\Kernel\Format::underline($resourceHandle, Format::UNDERLINE_SINGLE);
```
##### Style 

```php
Format::UNDERLINE_SINGLE;
Format::UNDERLINE_DOUBLE;
Format::UNDERLINE_SINGLE_ACCOUNTING;
Format::UNDERLINE_DOUBLE_ACCOUNTING;
```

