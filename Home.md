# End of Life (EOL)  
The software is no longer maintained by the original (and only) developer since October 2019. Latest version is v.1.1.3. This software repository has no more updates.

## New releases
Since July 2023, you can find a forked version that works with PHP8, including some issues fixes and new features, on his personal fork: 
* [COPS for PHP 8.x] https://github.com/mikespub-org/seblucas-cops

Note the mikespub-org/seblucas-cops its just a personal fork, feel free to use it, collaborate or contribute, but don't expect full support.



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
* [Opensearch in OPDS feed](https://github.com/seblucas/cops/wiki/Opensearch-in-OPDS-feed)
* [Url Rewriting with COPS](https://github.com/seblucas/cops/wiki/Url-Rewriting-with-COPS)
* [Howto - Synology](https://github.com/seblucas/cops/wiki/Howto---Synology)
* [Howto - PHP Embedded Server](https://github.com/seblucas/cops/wiki/Howto---PhpEmbeddedServer)
* [Full configuration with Nginx](https://github.com/seblucas/cops/wiki/Full-example-with-Nginx)
* [FAQ](https://github.com/seblucas/cops/wiki/FAQ)
* [Updating COPS translations](https://github.com/seblucas/cops/wiki/Update-translations)

## Version History
see [the official changelog](http://blog.slucas.fr/en/oss/calibre-opds-php-server-changelog)

Or you can also check the [releases](https://github.com/seblucas/cops/releases)

## Demo
* [Using any browser](http://cops-demo.slucas.fr/index.php)
* [Using OPDS client](http://cops-demo.slucas.fr/feed.php)

## Home page
http://blog.slucas.fr/en/oss/calibre-opds-php-server