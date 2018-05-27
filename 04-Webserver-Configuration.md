Last edited 26 MAY 2018
By:  @jonfinley

### Below are a few examples of webserver configurations to use when hosting the Monitorr application:

## LINUX & NGINX:

- NOTE:  "alias" should be set to the path where the Monitorr repo is cloned on the webserver's filesystem.
- NOTE: If you are running php7.1, make sure you update the version in the fastcgi_pass section below.

```
location /monitorr {
        alias /var/www/apps/monitorr/;
        location ~ \.php$ {
        fastcgi_pass unix:/run/php/php7.0-fpm.sock;
                include snippets/fastcgi-php.conf;
                fastcgi_param SCRIPT_FILENAME $request_filename;
                include fastcgi_params;
        }
}

```
## Docker & NGINX:

```
location /monitorr
{
		proxy_pass http://10.0.0.11:4078/monitorr;
		add_header X-Frame-Options SAMEORIGIN;
		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

## Windows & NGINX:

### Assumptions:

- Your PHP installation is installed to C:\nginx\php\
- PHP daemon is listening on 127.0.0.1:9000
- You cloned/downloaded the Monitorr repo to c:\nginx\www\Monitorr\
(so the main Monitorr index file should reside at c:\nginx\www\Monitorr\index.php)

- Your NGINX Block will look like this:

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
Reference:  http://nginxlibrary.com/resolving-no-input-file-specified-error/



## Testing:  
- Browse to "_[monitorr repo]/assets/php/phpinfo.php_"
- Your browser output should look like this:

<img src="https://i.imgur.com/4uhvw0W.png">







**If you need help, please join us on DISCORD here**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)