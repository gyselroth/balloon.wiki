**This procedure applies for balloon version < 2.0.0 only.**

## Requirements
To install and build balloon from source you need - besides the software mentioned in the README.md - the following software:
* [apidoc](https://www.npmjs.com/package/apidoc)
* [bower](https://www.npmjs.com/package/bower)
* yui-compressor

## Download
There are several ways to download the balloon sourcecode
* git clone
```bash
git clone https://github.com/gyselroth/balloon.git
 cd balloon
 ```
* download zip
```bash
wget https://github.com/gyselroth/balloon/archive/master.zip
unzip master.zip
cd balloon-master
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
balloon uses a bashscript for building.
When in the sourcecode directory you can just execute `./build.sh --full-build` to build balloon.
When called with the parameter `--full-build`, the buildscript automatically resolves all sourcecode dependencies like node modules or php libraries, runs all tests, fixes code style, minifies the javascript and generates the apidocs.
If you want to ommit any steps (not recommended) there are also independent targets for each step:
  * `./build.sh --bower`
  * `./build.sh --composer`
  * `./build.sh --test`
  * `./build.sh --php-cs-fixer`
  * `./build.sh --minify`
  * `./build.sh --apidoc`

## Configure balloon
balloon comes with example configuration files. The example for the ui configuration is in `dist/config.js` and the examples for the api configuration are in `dist/config.xml` and `dist/cli.xml`. Adapt the configuration to your own requirements and copy the ui configuration file to `src/httpdocs/ui/` and the api configuration files to `config/` in the sourcecode directory.

## Configure webserver
In order to make your balloon installation available you need to configure a webserver like apache or nginx (recommended).
An example configuration file for nginx is provided in the repository under `dist/nginx.site.conf`. Just replace `/path/to/vhost` with the path to balloon and `/path/to/ssl/` with the path to your ssl ca certificate, server certificate and server key.
