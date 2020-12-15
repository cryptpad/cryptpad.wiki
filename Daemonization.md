In production, it is often desirable to have server software run as a daemon that restarts automatically.

# foreverjs
If you would like to launch CryptPad as a background process, you can use [foreverjs](https://github.com/foreverjs/forever).

The server can be launched either by:

1. Navigating to the cryptpad directory: `forever start server.js`
2. Providing the working directory: `forever --workingDir /home/ansuz/code/web/cryptpad/ start /home/ansuz/code/web/cryptpad/server.js`

# systemd
You can also run it using [systemd](https://www.freedesktop.org/software/systemd/man/systemd.service.html). Here is an example unit file:

```
[Unit]
Description=CryptPad service

[Service]
ExecStart=/usr/bin/node /var/www/cryptpad/server.js
WorkingDirectory=/var/www/cryptpad
Restart=always

[Install]
WantedBy=multi-user.target
```

Or with another system user:

```
[Unit]
Description=CryptPad (The Zero Knowledge Cloud)
After=syslog.target network.target
### If using reverse proxy, uncomment or add below
#Requires=apache2.service
#Requires=nginx.service

[Service]
Type=simple
User=cryptpad
Group=cryptpad
Environment='PWD="/var/www/cryptpad"'
WorkingDirectory=/var/www/cryptpad
ExecStart=/usr/bin/node /var/www/cryptpad/server.js
TimeoutSec=30
RestartSec=2
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=cryptpad
Restart=always

### Modify these two values and uncomment them if you have lots of files and get an HTTP error 500 because of that
#LimitMEMLOCK=infinity
#LimitNOFILE=65535
### If you want to bind CryptPad to a port below 1024 uncomment the two values below
#CapabilityBoundingSet=CAP_NET_BIND_SERVICE
#AmbientCapabilities=CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

Save it as `cryptpad.service` under `/etc/systemd/system/`. Then, run `systemctl enable cryptpad`.
