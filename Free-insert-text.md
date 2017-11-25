#### Grammar

```php
insertText(int $row, int $column, string|int|double $data)
```

#### Examples
```php
$excel = new \Vtiful\Kernel\Excel($config);

$freeFile = $excel->fileName("free.xlsx")
    ->header(['name', 'age']);


for ($a = 0; $a < 10; $a++) {
    $textFile->insertText($a+1, 0, 'vikin');
    $textFile->insertText($a+1, 1, 10);
}

$freeFile->output();
```

> Notice: If you set the header, the line number needs +1.