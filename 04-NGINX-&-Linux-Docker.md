Last edited 26 MAY 2018
By:  @Logvin

### Below are a few examples of webserver configurations to use when hosting the Monitorr application:

## NGINX & Linux:

- NOTE:  "alias" should be set to the path where the Monitorr repo is cloned on the webserver's filesystem.
- NOTE: The example below is set for **PHP 7.0**, If you are running **7.1** or **7.2**, make sure you update the version in the fastcgi_pass section below.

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
## NGINX & Docker:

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



## Testing:  
- Browse to "_[monitorr repo]/assets/php/phpinfo.php_"
- Your browser output should look like this:

<img src="https://i.imgur.com/4uhvw0W.png">







**If you need help, please join us on DISCORD here**:  [![Discord](https://img.shields.io/discord/102860784329052160.svg)](https://discord.gg/YKbRXtt)