Last edited 05 DEC 17
By:  @seanvree

## Configuring Monitorr in Windows using the NGINX webserver platform:

### Assumptions:

- Your PHP installation is installed to C:\nginx\php\
- PHP daemon is listening on 127.0.0.1:9000
- You cloned/downloaded the Monitorr repo to c:\nginx\www\Monitorr\
(so the main Monitorr index file should reside at c:\nginx\www\Monitorr\index.php)

### CONFIG:

Your NGINX Block will look like this:

```
        location /monitorr { 
            root c:/nginx/www;
            autoindex on;
            index index.php;
            location ~ .php$ {
                include        fastcgi_params;
                fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
                fastcgi_pass   127.0.0.1:9000;
                fastcgi_index  index.php;
                }
            }
```

### Testing:  
Browse to yourhost.com/www/monitorr/assets/php/phpinfo.php
Your browser output should look like this:

![PHP_NGIX](https://i.imgur.com/PhMIuPz.png)




Reference:  http://nginxlibrary.com/resolving-no-input-file-specified-error/

**If you need help, please join us on DISCORD here**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)

