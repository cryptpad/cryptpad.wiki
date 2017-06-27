If you would like to launch CryptPad as a background process, you can use [foreverjs](https://github.com/foreverjs/forever).

The server can be launched either by:

1. Navigating to the cryptpad directory, and running `forever start server.js`, OR
2. providing the working directory from anywhere else, like so
  * `forever --workingDir /home/ansuz/code/web/cryptpad/ start /home/ansuz/code/web/cryptpad/server.js`
