```php
$excel = new \Vtiful\Kernel\Excel($config);

$handle = $excel->fileName('tutorial01.xlsx')
    ->getHandle();
```