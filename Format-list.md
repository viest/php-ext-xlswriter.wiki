### Bold

```php
$format    = new \Vtiful\Kernel\Format($fileHandle);
$boldStyle = $format->bold()->toResource();
```
### Italic

```php
$format      = new \Vtiful\Kernel\Format($fileHandle);
$italicStyle = $format->italic()->toResource();
```
### Underline

##### Grammar

```php
underline(resource $resourchHandle, Format::const $style)
```

##### Examples

```php
$format         = new \Vtiful\Kernel\Format($fileHandle);
$underlineStyle = $format->underline(Format::UNDERLINE_SINGLE)->toResource();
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
$format     = new \Vtiful\Kernel\Format($fileHandle);
$alignStyle = $format
                ->align(Format::FORMAT_ALIGN_CENTER, Format::FORMAT_ALIGN_VERTICAL_CENTER)
                ->toResource();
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

