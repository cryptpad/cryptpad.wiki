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

# Apache virtual host file via with domain via SSL

On Apache 2.4 via SSL only this Apache config seems to work

```
<VirtualHost *:443>
	ServerName cryptpad.domain.com
	ServerAdmin admin@domain.com

    # Turn SSL on 
    SSLEngine on
    SSLProxyEngine On
    
    # ProxyPreserveHost On to prevent SSL handshake fail for valid domainn. 
    # Note: requires valid SSL Certificate obviously
    ProxyPreserveHost On

    # Do not enable proxying with ProxyRequests until you have secured your server.
    # Open proxy servers are dangerous both to your network and to the Internet at large.
    ProxyRequests Off   

    # Certificate chain. Note: also add these in Cryptpad config.js as privKeyAndCertFiles value
    SSLCertificateFile /etc/letsencrypt/live/cryptdrive.tempestas.nl/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/cryptdrive.tempestas.nl/privkey.pem
    Include /etc/letsencrypt/options-ssl-apache.conf

    # This is the "httpSafePort" from the Cryptpad config.js.
    # Not sure if this should be here. Note: in my setup changing this to port 3000 results in a 502 proxy error 
    ProxyPass / http://localhost:3001/
    ProxyPassReverse / http://localhost:3001/

    # Activate the Apache RewriteEngine
    RewriteEngine On

    # Catch websocket requests. Change this to value of your websocketPath in Cryptpad config.js
    RewriteCond %{REQUEST_URI}  ^/cryptpad_websocket     [NC]

    # Rewrite to secure websocket. Port number should be value of httpPort in Cryptpad config.js 
    RewriteRule /(.*)           wss://localhost:3000/$1  [P]

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```
