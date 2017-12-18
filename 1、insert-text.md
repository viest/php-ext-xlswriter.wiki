#### Grammar

```php
insertText(int $row, int $column, string|int|double $data[, string $format])
```

#### Examples
```php
$excel = new \Vtiful\Kernel\Excel($config);

$freeFile = $excel->fileName("free.xlsx")
    ->header(['name', 'age']);


for ($index = 0; $index < 10; $index++) {
    $textFile->insertText($index+1, 0, 'vikin');
    $textFile->insertText($index+1, 1, 1000, '#,##0');
}

$freeFile->output();
```

> Notice: If you set the header, the line number needs +1.