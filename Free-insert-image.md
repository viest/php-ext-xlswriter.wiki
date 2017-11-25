> Notice: Only local images can be inserted

#### Grammar

```php
insertImage(int $row, int $column, string $localImagePath)
```

#### Examples

```php
$excel = new \Vtiful\Kernel\Excel($config);

$freeFile = $excel->fileName("free.xlsx")
    ->header(['name', 'age']);

$freeFile->insertImage(5, 0, '/vagrant/ASW-G-66.jpg');

$freeFile->output();
```