**This procedure applies for balloon version >= 2.0.0 only.**

## Requirements
To install and build balloon from source you need - besides the software mentioned in the README.md - the following software:
* make
* composer
* npm

## Download
There are several ways to download the balloon sourcecode
* git clone
```bash
git clone https://github.com/gyselroth/balloon.git
cd balloon
git checkout v2
 ```
* download zip
```bash
wget https://github.com/gyselroth/balloon/archive/v2.zip
unzip v2.zip
cd balloon-v2
```
* download and extract zip or tarball of the desired VERSION from the release page
  * zip
```bash
wget https://github.com/gyselroth/balloon/archive/VERSION.zip
unzip VERSION.zip
cd balloon-VERSION
```
  * tarball
```bash
wget https://github.com/gyselroth/balloon/archive/VERSION.tar.gz
tar -xzf VERSION.tar.gz
cd balloon-VERSION
```

## Build
Starting with version 2.0.0, balloon uses a Makefile.
When in the sourcecode directory you can just run `make build` to build balloon.
The `build` target automatically resolves all sourcecode dependencies like node modules or php libraries, runs all tests, fixes code style and generates the apidocs.
If you want to ommit some step (not recommended) there are also independent targets for each step:
  * `make npm`
  * `make composer`
  * `make phpunit`
  * `make phpcs-check`
  * `make apidoc`

## Configure balloon
balloon is fully functional configured by default.
Additionally balloon comes with an example configuration file `config/config.example.xml`. If you want to adapt the configuration to your own requirements, copy this file and make your modifications.
```bash
cp config/config.example.xml config/config.xml
vi config/config.xml
```

## Configure webserver
In order to make your balloon installation available you need to configure a webserver like apache or nginx (recommended).
An example configuration file for nginx is provided in the repository under `packaging/nginx.site.conf`. Just replace `/path/to/vhost` with the path to balloon and `/path/to/ssl/` with the path to your ssl ca certificate, server certificate and server key.
