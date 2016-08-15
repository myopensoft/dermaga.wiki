In Nginx default.conf file (/etc/nginx/conf.d/default.conf):
```
server {
    listen 80;
    server_name localhost;

    root /var/www/html/dermaga/www;
    index index.php;

    location / {
            try_files $uri $uri/ /index.php?$args;

            location ~ \.php$ {
                    include fastcgi.conf;
            }
    }

    location /admin {
            return 301 /admin/;
    }

    location /admin/ {
            alias /var/www/html/dermaga/www/;
            try_files $uri $uri/ @handler;

            location ~ \.php$ {
                    include fastcgi.conf;
            }
    }

    location @handler {
            rewrite / /admin/index.php?$args;
    }
}
```

You can you the following config for fastcgi configuration and make sure to save in in /etc/nginx/fastcgi.conf
```
fastcgi_pass   127.0.0.1:9000;
fastcgi_index  index.php;
fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
#fastcgi_buffer_size 128k;
#fastcgi_buffer 256 16k;
#fastcgi_busy_buffer_size 256k;
#fastcgi_temp_file_write 256k;
#fastcgi_read_timeout 150;
include        fastcgi_params;
```