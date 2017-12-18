### Grammar

```php
mergeCells(string $scope, string $data);
```
> `scope` format is `star:end`

### Examples

```php
$excel->fileName("test.xlsx")
        ->mergeCells('A1:C1', 'Merge cells')
        ->output();
```