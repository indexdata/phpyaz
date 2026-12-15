# PHPYAZ

PHPYAZ is a PHP extension for searching and retrieving records from Z39.50 servers using the YAZ toolkit.
It supports parallel searches across multiple servers, record retrieval, and index scanning.
It supports PHP 7.0 and later, including PHP 8.6.

## Windows builds

The [Windows workflow](.github/workflows/build-phpyaz-windows.yaml) builds
and tests `php_yaz.dll` for PHP 8.3 ZTS (`ts`) and PHP 8.4 NTS (`nts`) on
pushes to master and pull requests. These two extension jobs share one VS2022
YAZ build. To build all six variants (PHP 8.3, 8.4 and 8.6, each with ZTS and
NTS), select **Actions → Build phpyaz on Windows → Run workflow** and choose
the branch containing the workflow, then enter an existing PHPYAZ release
tag in the required `tag` field. The workflow validates the tag before building
and uses its resolved commit for every PHP variant. YAZ is built from `master`.
The architecture matrix currently contains `x64`; add
`x86` to both jobs' `arch` lists to enable 32-bit builds.

The PHP extension uses the toolchain matching official PHP binaries: VS2019
for PHP 8.3, VS2022 for PHP 8.4, and VS2026 for PHP 8.6. YAZ is compiled from
source once per compiler and architecture, using VS2022 for PHP 8.3/8.4 and
VS2026 for PHP 8.6. It links dynamically with libxml2, libxslt and iconv;
ICU and stemmer are not needed. Dependencies come from vcpkg, with cached builds.

Download the matching `phpyaz-php<version>-<ts|nts>-vs<year>-<arch>-with-deps`
artifact for a ZIP containing the extension, runtime DLLs, licenses and
installation instructions. Each ZIP has an accompanying `.sha256` file and
contains `SHA256SUMS` for its files, including `ext/php_yaz.dll`.
The bundled `build-info.txt` records the PHPYAZ source ref and commit.
The run summary lists download links and SHA256 hashes for each bundle and DLL.
The workflow checks that the packaged extension loads and runs the PHPYAZ tests
before uploading this bundle. See [Windows installation](.github/windows-install.txt).

## Documentation and project links

- [PHP YAZ manual](https://www.php.net/manual/en/book.yaz.php) — installation, examples, and function reference.
- [PHPYAZ project](https://www.indexdata.com/phpyaz)
- [YAZ toolkit](https://www.indexdata.com/yaz)
