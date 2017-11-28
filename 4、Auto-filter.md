```php
$excel->fileName("test.xlsx")
        ->header(['name', 'age'])
        ->data($data)
        ->autoFilter("A1:B11")
        ->output();
```