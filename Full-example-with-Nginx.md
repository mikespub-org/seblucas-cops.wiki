Here is the nginx configuration file :

```
server {

    listen [::]:80;

    server_name opds.mydomain.com;

    access_log  /var/log/nginx/opds.access.log;
    error_log /var/log/nginx/opds.error.log;
    root   /var/www/opds;
    index index.php;

    #Useful only for Kobo reader - no longer needed for COPS 3.x
    #location /download/ {
    #      rewrite ^/download/(\d+)/(\d+)/.*\.(.*)$ /index.php/fetch/$2/$1/ignore.$3 last;
    #      rewrite ^/download/(\d+)/.*\.(.*)$ /index.php/fetch/0/$1/ignore.$2 last;
    #      break;
    #}

    #Can break loading the images - if you don't see anything, comment
    location ~ ^/images.*\.(gif|png|ico|jpg)$ {
          expires 31d;
    }
    #Can also break loading the images, comment if it happens
    location ~ .(js|css|eot|svg|woff|ttf)$ {
          expires 31d;
    }

    #Not necessarily correct, it depends on distro.
    location ~ ^(.+\.php)(.*)$ {
       fastcgi_split_path_info ^(.+\.php)(.*)$;
       if (!-f $document_root$fastcgi_script_name) { return 404; }
       #fastcgi_pass    unix:/tmp/fcgi.sock;
       fastcgi_pass 127.0.0.1:9000;
       fastcgi_index index.php;
       include /etc/nginx/fastcgi_params;
    }

    location /books {
        root /;
        internal;
    }
}
```

And the COPS's config/local.php :

```php
if (!isset($config)) {
    $config = [];
}

$config['calibre_directory'] = '/books/';

$config['cops_full_url'] = 'opds.mydomain.com'; 

$config['cops_x_accel_redirect'] = "X-Accel-Redirect";

// @deprecated 1.3.1 use absolute paths in calibre_directory
//$config['calibre_internal_directory'] = '';

// Useful only for Kobo reader - no longer needed for COPS 3.x
//$config['cops_use_url_rewriting'] = "1";
```
