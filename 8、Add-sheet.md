### Grammar

```php
addSheet([string $sheetName]);
```

### Examples

```php
$config = [
    'path' => './filePath'
];

$excel = new \Vtiful\Kernel\Excel($config);

// A sheet is automatically created here
$fileObject = $excel->fileName("tutorial01.xlsx");

$fileObject->header(['name', 'age'])
    ->data([['viest', 21]]);

// Add a sheet to the file
$fileObject->addSheet()
    ->header(['name', 'age'])
    ->data([['wjx', 22]]);

// Finally, the final output file
$filePath = $fileObject->output();
```