# Reverse Proxy Configurations

1. [Simple without subdirectory](#simple-without-subdirectory)
1. [Simple with COPS accessible in "subdirectory"](#simple-with-cops-accessible-in-subdirectory)
1. [Complex with multiple entrypoints](#complex-with-multiple-entrypoints)
1. [Debugging proxy configurations](#debugging-proxy-configurations)
1. [Using CDN for COPS resources](#using-cdn-for-cops-resources)
1. [Using external storage for Calibre library](#using-external-storage-for-calibre-library)

## Simple without subdirectory

```mermaid
flowchart LR
  client((Internet))
  proxy[Reverse Proxy<br/><a href='#'>https://cops.site.com/</a>]
  cops[COPS<br/><a href='#'>http://127.0.0.1:8080/</a>]
  client --> proxy --> cops
```

No change needed in `config/local.php`

If you want to enforce going via reverse proxy, specify `cops_full_url` in `config/local.php`:

```php
// specify with full host url
$config['cops_full_url'] = 'https://cops.site.com/';
```

## Simple with COPS accessible in "subdirectory"

```mermaid
flowchart LR
  client((Internet))
  proxy[Reverse Proxy<br/><a href='#'>https://www.site.com/cops/</a>]
  cops[COPS<br/><a href='#'>http://127.0.0.1:8080/</a>]
  client --> proxy --> cops
```

Specify `cops_full_url` in `config/local.php`:

```php
// specify proxy prefix
$config['cops_full_url'] = '/cops/';
// or with full host url
//$config['cops_full_url'] = 'https://www.site.com/cops/';
```

## Complex with multiple entrypoints

```mermaid
flowchart LR
  client((Internet))
  proxy[Reverse Proxy<br/><a href='#'>https://www.site.com/cops/</a>]
  cops[COPS<br/><a href='#'>http://172.18.0.2/</a>]
  docker[Docker<br/><a href='#'>http://172.17.0.1/books/</a>]
  internal((Internal))
  direct((Direct))
  client --> proxy --> docker --> cops
  internal --> docker
  direct --> cops
```

a. Specify `cops_trusted_proxies` and `cops_trusted_headers` in `config/local.php`:

```php
// specify trusted proxies (add as needed)
$config['cops_trusted_proxies'] = '172.18.0.1';
// specify trusted headers (adapt based on proxy configuration)
$config['cops_trusted_headers'] = ['x-forwarded-host', 'x-forwarded-proto', 'x-forwarded-prefix'];
```

See https://symfony.com/doc/current/deployment/proxies.html for more information

Sample Caddyfile with [caddy as reverse proxy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#examples) for /books/* in Docker:
```
:80 {
        handle_path /books/* {
                reverse_proxy cops:80 {
                        # https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#defaults
                        # https://symfony.com/doc/current/deployment/proxies.html#reverse-proxy-in-a-subpath-subfolder
                        header_up X-Forwarded-Prefix /books
                }
        }

        respond "Hello, world!"
}
```

b. Or add some logic in `config/local.php` to adapt `cops_full_url` based on server request:

```php
if ($_SERVER['REMOTE_ADDR'] === '172.18.0.1') {
    $via = $_SERVER['HTTP_X_FORWARDED_HOST'] ?? '';
    if ($via === 'www.site.com') {
        $config['cops_full_url'] = 'https://www.site.com/cops/';
    } elseif ($via === '172.17.0.1') {
        $config['cops_full_url'] = 'http://172.17.0.1/books/';
    }
}
```

## Debugging proxy configurations

If you're not quite sure the reverse proxy configurations you made are doing what they're supposed to, have a look at the `/checkconfig.php` page, especially the section "Check if the base URL looks OK".

It will show you the base URL as seen by COPS locally, any `cops_full_url` you defined in `config/local.php` or the `cops_trusted_proxies` and `cops_trusted_headers` and their respective values that COPS received for that request

## Using CDN for COPS resources

```mermaid
flowchart LR
  client((Internet))
  cdn[Fastly CDN<br/><a href='#'>https://fastly.site.com/cops/</a>]
  site[Reverse Proxy or COPS<br/><a href='#'>https://www.site.com/cops/</a>]
  client -- images etc. --> cdn --> site
  client -- pages --> site
```

Specify `cops_resources_cdn` in `config/local.php`:

```php
// this will replace the base url or full url for images, files etc.
$config['cops_resources_cdn'] = 'https://fastly.site.com/cops/';
```

Note: you will need to set Access-Control-Allow-Origin in cache for jquery/fetch requests with Origin headers

For example with Fastly CDN: https://docs.fastly.com/en/guides/enabling-cross-origin-resource-sharing

```vcl
 # Cache condition COPS Origin : 10
 if ( req.url ~ "^/cops" && req.http.Origin ) {
   # Header rewrite CORS Allow : 10
   # set resp.http.Access-Control-Allow-Origin = "*";
   set resp.http.Access-Control-Allow-Origin = req.http.Origin;
 }
```

## Using external storage for Calibre library

In case your Calibre library is stored on an external cloud, the easiest approach is to *sync* or *mount* the external storage on your COPS server.

For SMB/CIFS shares or WebDAV folders you can use the `mount` command on Linux, for other cloud storage you can use [rclone](https://rclone.org/) or a specific client to make the external storage "available" to COPS. See also [issue #129](https://github.com/mikespub-org/seblucas-cops/issues/129) for some ideas or work-arounds in case you have special constraints.

If that is not an option, or you prefer to access the external storage directly for all Calibre files, you can use the "external storage" option in COPS.
Not all features will be available in this configuration, e.g. no kepub version or metadata updates, and no monocle epub reader.

```mermaid
flowchart LR
  client((Internet))
  storage[External Storage<br/><a href='#'>https://external.storage.com/calibre/</a>]
  site[Reverse Proxy or COPS<br/><a href='#'>https://www.site.com/cops/</a>]
  database[metadata.db]
  client -- Calibre --> storage
  client -- pages --> site
  site <-.- database
```

Specify `calibre_external_storage` in `config/local.php`:

```php
// For example a static website, AWS S3 bucket, Nextcloud site, Google Drive, ...
$config['calibre_external_storage'] = 'https://external.storage.com/calibre/';
```

Note: you will still need to *copy* the Calibre `metadata.db` database file to the `$config['calibre_directory']` directory on your COPS server.
