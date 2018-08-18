## 1、Install the dependencies

#### Ubuntu

```bash
sudo apt-get install -y zlib1g-dev
```

#### Mac

```bash
brew install zlib
```

#### Windows

> Build the basic PHP build environment.

```bash
cd PHP_BUILD_PATH/deps

DownloadFile http://zlib.net/zlib-1.2.11.tar.gz
7z x zlib-1.2.11.tar.gz > NUL
7z x zlib-1.2.11.tar > NUL
cd zlib-1.2.11
cmake -G "Visual Studio 14 2015" -DCMAKE_BUILD_TYPE="Release" -DCMAKE_C_FLAGS_RELEASE="/MT"
cmake --build . --config "Release"
```

Add the lib path to the `LIB` environment variable.

## 2、Install Extension

### Recommended Way

```bash
// Unix
pecl install xlswriter

// Windows Download DLL
https://pecl.php.net/package/xlswriter
```

### Compiling

##### Unix

```bash
git clone https://github.com/viest/php-ext-excel-export.git
cd php-ext-excel-export
phpize && ./configure
make && make install
```
add the `extension=xlswriter.so` to `php.ini` file.