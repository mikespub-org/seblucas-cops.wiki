## Supported Formats
COPS provides web-based ebook readers for these ebook formats
- [EPUB](#epub-reader)
- [CBZ/CBR/CBT](#comics-cbzcbrcbt)
- [PDF](#pdf-viewer)

## EPUB Reader

```php
/*
 * Choose preferred epub reader when viewing epub files online:
 * 'monocle' (default)
 * 'epubjs'
 * 'custom-reader.html?url=' (custom reader template - adapt as needed)
 */
$config['cops_epub_reader'] = 'monocle';
```

### Epub.js

Based on [Epub.js Reader](https://github.com/mikespub-org/intity-epubjs-reader)

<img width="1120" height="414" alt="Screenshot 2026-01-24 163549" src="https://github.com/user-attachments/assets/7ac8143e-6c34-4ab1-b3c7-451a789484b0" />

### Monocle

Based on [Monocle](https://github.com/mikespub-org/seblucas-cops/tree/main/resources/monocle)

<img width="1345" height="320" alt="Screenshot 2026-01-24 163803" src="https://github.com/user-attachments/assets/f68172cc-ca2d-4f3f-91bd-bd73267438c1" />

### Custom Reader

Adapt [templates/custom-reader.html](https://github.com/mikespub-org/seblucas-cops/blob/main/templates/custom-reader.html) with other Javascript-based EPUB reader script, with `?url=...` or similar to pass along the EPUB link.

<img width="1349" height="355" alt="Screenshot 2026-01-24 164135" src="https://github.com/user-attachments/assets/df1923d8-9b38-4433-92c0-d34e5a68e633" />

## Comics (CBZ/CBR/CBT)

```php
/*
 * Choose comic-reader template URL when viewing comic files online:
 * '' (default)
 * 'comic-reader.html?url='
 * 'codedread-kthoom.html?bookUri=' (with mikespub/codedread-kthoom package)
 *
 * Note: for kthoom please install the package with composer:
 *
 * $ composer require mikespub/codedread-kthoom
 */
$config['cops_comic_reader'] = '';
```

Based on [Web Comic Reader](https://github.com/mikespub-org/afzafri-Web-Comic-Reader), @codedread [kthoom](https://github.com/mikespub-org/codedread-kthoom) or other comic reader

## PDF Viewer

```php
/*
 * Choose pdfjs-viewer template URL when viewing pdf files online:
 * '' (default)
 * 'pdfjs-viewer.html?file='
 *
 * Note: the release package cops-3.x.x-php82.zip only contains
 * minimal parts of the mozilla/pdfjs-dist package. If your PDF
 * shows errors, please install the full package with composer:
 *
 * $ rm -r vendor/mozilla/pdfjs-dist/
 * $ composer install -o
 */
$config['cops_pdfjs_viewer'] = '';
```

Based on [Mozilla PDF.js](https://github.com/mozilla/pdf.js)
