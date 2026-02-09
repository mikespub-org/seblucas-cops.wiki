## New releases
Since July 2023, you can find a forked version that works with PHP8, including some issues fixes and new features, on his personal fork: 
* [COPS for PHP 8.x] https://github.com/mikespub-org/seblucas-cops

Note the mikespub-org/seblucas-cops its just a personal fork, feel free to use it, collaborate or contribute, but don't expect full support.

## New or updated Wiki pages

* 2026-02-09 Update [Full example with Nginx](https://github.com/mikespub-org/seblucas-cops/wiki/Full-example-with-Nginx) with mapping of filepath for x-accel-redirect
* 2026-02-05 Add sample Caddyfile with [caddy as reverse proxy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#examples) in [Reverse proxy configurations](https://github.com/mikespub-org/seblucas-cops/wiki/Reverse-proxy-configurations)
* 2026-01-24 Add [Custom eBook Readers](https://github.com/mikespub-org/seblucas-cops/wiki/Custom-eBook-Readers) page
* 2025-12-17 Save [Original Project Page](https://github.com/mikespub-org/seblucas-cops/wiki/Original-Project-Page) (blog <http://blog.slucas.fr/en/oss/calibre-opds-php-server>)
* 2025-09-28 Add integration with other PHP frameworks in [Framework/README.md](https://github.com/mikespub-org/seblucas-cops/blob/main/src/Framework/README.md)
* 2025-05-13 Add [Using external storage for Calibre library](https://github.com/mikespub-org/seblucas-cops/wiki/Reverse-proxy-configurations#using-external-storage-for-calibre-library) in [Reverse proxy configurations](https://github.com/mikespub-org/seblucas-cops/wiki/Reverse-proxy-configurations)
* 2025-05-12 Add [Using CDN for COPS resources](https://github.com/mikespub-org/seblucas-cops/wiki/Reverse-proxy-configurations#using-cdn-for-cops-resources) in [Reverse proxy configurations](https://github.com/mikespub-org/seblucas-cops/wiki/Reverse-proxy-configurations)
* 2025-04-11 Fix links in [Reverse proxy configurations](https://github.com/mikespub-org/seblucas-cops/wiki/Reverse-proxy-configurations)
* 2024-10-16 Rename config_local.php to config/local.php and adapt URLs in Wiki pages
* 2024-09-13 COPS Architecture & Design (2.7.x and later) moved to [DESIGN.md](https://github.com/mikespub-org/seblucas-cops/blob/main/DESIGN.md)
* 2024-06-06 [Update translations](https://github.com/mikespub-org/seblucas-cops/wiki/Update-translations)
* 2024-05-05 [Reverse proxy configurations](https://github.com/mikespub-org/seblucas-cops/wiki/Reverse-proxy-configurations)
* 2024-03-21 [Url Rewriting with COPS](https://github.com/mikespub-org/seblucas-cops/wiki/Url-Rewriting-with-COPS)
* 2023-09-24 [Home Assistant COPS Add‐on](https://github.com/mikespub-org/seblucas-cops/wiki/Home-Assistant-COPS-Add%E2%80%90on)
* 2023-09-24 [New sorting & filtering options in OPDS catalog](https://github.com/mikespub-org/seblucas-cops/wiki/New-sorting-&-filtering-options-in-OPDS-catalog)

# COPS aka Calibre OPDS (and HTML) PHP Server
## Why ?

COPS is a light alternative to Calibre content server / Calibre2OPDS. 

## Features
* Fully compliant OPDS catalog with Opensearch. 
* Web browsable catalog accessible on every device (smartphone, tablet, e-ink eReader, ...).
* HTML5 / CSS3 interface with responsive design and client side rendering for speed.
* Multiple Calibre database support in a single COPS install.
* Epub metadata update like Calibre Content Server (enable it with $config['cops_update_epub-metadata']) : If you fixed the author name / a tag / the serie name of a book in Calibre, then the epub you'll download with COPS will contain the fix.
* Calibre custom columns.
* Facets in the OPDS feed to filter book list (the only OPDS clients supporting it are Mantano Reader and Bluefire for now).
* Multilanguage : English, French, German, Russian, Spanish, Catalan, Italian, Norwegian Bokmål, Chinese.
* ...



## Howto / FAQ
* [Access your library as an OPDS feed](https://github.com/mikespub-org/seblucas-cops/wiki/OPDS-Catalog)
* [Opensearch in OPDS feed](https://github.com/mikespub-org/seblucas-cops/wiki/Opensearch-in-OPDS-feed)
* [Url Rewriting with COPS](https://github.com/mikespub-org/seblucas-cops/wiki/Url-Rewriting-with-COPS)
* [Howto - Synology](https://github.com/mikespub-org/seblucas-cops/wiki/Howto---Synology)
* [Howto - PHP Embedded Server](https://github.com/mikespub-org/seblucas-cops/wiki/Howto---PhpEmbeddedServer)
* [Full configuration with Nginx](https://github.com/mikespub-org/seblucas-cops/wiki/Full-example-with-Nginx)
* [FAQ](https://github.com/mikespub-org/seblucas-cops/wiki/FAQ)
* [Updating COPS translations](https://github.com/mikespub-org/seblucas-cops/wiki/Update-translations)

## Version History
see [the official changelog](https://github.com/mikespub-org/seblucas-cops/blob/main/CHANGELOG.md)

Or you can also check the [releases](https://github.com/mikespub-org/seblucas-cops/releases)

## Demo (original)
* [Using any browser](http://cops-demo.slucas.fr/index.php)
* [Using OPDS client](http://cops-demo.slucas.fr/feed.php)

## Home page
https://github.com/mikespub-org/seblucas-cops (this fork)
http://blog.slucas.fr/en/oss/calibre-opds-php-server (original)
