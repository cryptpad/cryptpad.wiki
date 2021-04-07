CryptPad's application server serves static assets (HTML, Javascript, CSS, etc.) and also handles active connections via a websocket server. This basic configuration is designed to be very easy to configure for the purpose of local development, but it does not protect traffic with SSL or handle many concurrent users particularly well.

In a production environment we recommend that you use NGINX for the following reasons:

1. Protect traffic with SSL (so your users can reach your instance via HTTPS)
2. Scale to many more users by serving static content with a more scalable webserver instead of the single-threaded NodeJS webserver that is built-in
3. Allow the application server to focus exclusively on handling websocket connections

> **WARNING**: CryptPad cannot run in a subfolder. Make sure you configure your server to access it through the root domain or a subdomain.

Note that the version of Nginx distributed by your operating system may not support websockets.
We recommend at least version `1.10.3`.

We provide [an example NGINX config file](https://github.com/xwiki-labs/cryptpad/blob/main/docs/example.nginx.conf), however, please note that while we do our best to provide a working example **it is provided AS-IS, WITHOUT ANY WARRANTY**.

The development team is available to provide paid support contracts on a contractual basis (see our [organizational plans](https://cryptpad.fr/accounts/#org) for an idea of our prices), otherwise, requests for assistance can be directed to the community in our Matrix/IRC channel.

