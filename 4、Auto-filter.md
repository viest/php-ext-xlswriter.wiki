### Grammar

```php
autoFilter(string $scope);
```
> `scope` format is `star:end`

### Examples

```php
$excel->fileName("test.xlsx")
        ->header(['name', 'age'])
        ->data($data)
        ->autoFilter("A1:B11")
        ->output();
```