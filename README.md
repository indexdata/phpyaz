# PHPYAZ

PHPYAZ is a PHP extension for searching and retrieving records from Z39.50 servers using the YAZ toolkit.
It supports parallel searches across multiple servers, record retrieval, and index scanning.
It supports PHP 7.0 and later, including PHP 8.6.

## Search by title

This example searches the MARC database at `z3950.indexdata.com` for titles
containing “computer” and prints up to three MARC 21 records. In YAZ's prefix
query syntax, `@attr 1=4` selects the title index.

```php
<?php
$conn = yaz_connect("z3950.indexdata.com/marc");
yaz_syntax($conn, "marc21");
yaz_range($conn, 1, 3);
yaz_search($conn, "rpn", "@attr 1=4 computer");
yaz_wait();

if (yaz_errno($conn)) {
    echo yaz_error($conn), "\n";
} else {
    $hits = yaz_hits($conn);
    echo "Found $hits records\n";
    for ($i = 1; $i <= min(3, $hits); $i++) {
        echo yaz_record($conn, $i, "string"), "\n";
    }
}
yaz_close($conn);
```

`yaz_search()` queues the search. To search several servers in parallel,
queue a search on each connection before calling `yaz_wait()` once.

## Documentation and project links

- [PHP YAZ manual](https://www.php.net/manual/en/book.yaz.php) — installation, examples, and function reference.
- [PHPYAZ project](https://www.indexdata.com/phpyaz)
- [YAZ toolkit](https://www.indexdata.com/yaz)
- [Windows Build](WINDOWS_BUILD.md)
