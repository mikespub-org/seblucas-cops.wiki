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

    # use internal redirect location for X-Accel-Redirect - do not use /books/ or other COPS urls with front controller
    location /_redirect_/ {
        internal;
        alias /books/;
    }

    # use front controller for COPS
    location ~ ^/(?!(index\.php|_redirect_)) {
        try_files $uri /index.php$request_uri;
    }

    # deny access to .htaccess/.htpasswd files
    location ~ /\.ht {
        deny all;
    }
}
```

And the COPS's config/local.php :

```php
if (!isset($config)) {
    $config = [];
}

$config['calibre_directory'] = '/books/';

// use front controller for nicer URLs
$config['cops_front_controller'] = 'index.php';

$config['cops_full_url'] = 'opds.mydomain.com'; 

$config['cops_x_accel_redirect'] = "X-Accel-Redirect";

// map /books/ to internal redirect location for COPS 4.2+
$config['cops_x_accel_mapping'] = [
    '/books/' => '/_redirect_/',
];
```
