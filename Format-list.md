### Bold

```php
$boldStyle = \Vtiful\Kernel\Format::bold($resourceHandle);
```
### Italic

```php
$italicStyle = \Vtiful\Kernel\Format::italic($resourceHandle);
```
### Underline

##### Grammar

```php
underline(resource $resourchHandle, Format::const $style)
```

##### Examples

```php
$underlineStyle = \Vtiful\Kernel\Format::underline($resourceHandle, Format::UNDERLINE_SINGLE);
```
##### Style 

```php
Format::UNDERLINE_SINGLE;
Format::UNDERLINE_DOUBLE;
Format::UNDERLINE_SINGLE_ACCOUNTING;
Format::UNDERLINE_DOUBLE_ACCOUNTING;
```

### Align

##### Grammar

```php
align(resource $resourchHandle, Format::const ...$style)
```

##### Examples

```php
$underlineStyle = \Vtiful\Kernel\Format::align($resourceHandle, Format::FORMAT_ALIGN_CENTER, Format:: FORMAT_ALIGN_VERTICAL_CENTER);
```
##### Style 

```php
Format::FORMAT_ALIGN_LEFT;
Format::FORMAT_ALIGN_CENTER;
Format::FORMAT_ALIGN_RIGHT;
Format::FORMAT_ALIGN_FILL;
Format::FORMAT_ALIGN_JUSTIFY;
Format::FORMAT_ALIGN_CENTER_ACROSS;
Format::FORMAT_ALIGN_DISTRIBUTED;
Format::FORMAT_ALIGN_VERTICAL_TOP;
Format::FORMAT_ALIGN_VERTICAL_BOTTOM;
Format::FORMAT_ALIGN_VERTICAL_CENTER;
Format::FORMAT_ALIGN_VERTICAL_JUSTIFY;
Format::FORMAT_ALIGN_VERTICAL_DISTRIBUTED;
```

