In production, it is often desirable to have server software run as a daemon that restarts automatically.

# foreverjs
If you would like to launch CryptPad as a background process, you can use [foreverjs](https://github.com/foreverjs/forever).

The server can be launched either by:

1. Navigating to the cryptpad directory, and running `forever start server.js`, OR
2. providing the working directory from anywhere else, like so
  * `forever --workingDir /home/ansuz/code/web/cryptpad/ start /home/ansuz/code/web/cryptpad/server.js`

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

Save it as `cryptpad.service` under `/etc/systemd/system/`. Then, run `systemctl enable cryptpad`.
