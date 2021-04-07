In production, it is often desirable to have server software run as a daemon that restarts automatically.

# foreverjs
If you would like to launch CryptPad as a background process, you can use [foreverjs](https://github.com/foreverjs/forever).

The server can be launched either by:

1. Navigating to the cryptpad directory: `forever start server.js`
2. Providing the working directory: `forever --workingDir /home/ansuz/code/web/cryptpad/ start /home/ansuz/code/web/cryptpad/server.js`

# systemd

You can also run it using [systemd](https://www.freedesktop.org/software/systemd/man/systemd.service.html). An example unit file is available at [cryptpad/docs/cryptpad.service](https://github.com/xwiki-labs/cryptpad/blob/main/docs/cryptpad.service)

Save it as `cryptpad.service` under `/etc/systemd/system/`. Then, run `systemctl enable cryptpad`.
