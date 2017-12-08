# Apache virtual host file

Replace localhost by the IP of your server and 3000 by your custom port if different.
Make sure you have loaded mod_proxy_wstunnel.

```
<VirtualHost *:80>
        ServerName domain.ext
        ServerAdmin webmaster@marc.fun

        ProxyPass / http://localhost:3000/
        ProxyPassReverse / http://localhost:3000/
        ProxyRequests Off
        ProxyPreserveHost Off

        RewriteEngine on
        RewriteCond %{HTTP:UPGRADE} ^WebSocket$ [NC]
        RewriteCond %{HTTP:CONNECTION} Upgrade$ [NC]
        RewriteRule .* ws://localhost:3000%{REQUEST_URI} [P]

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```