In production, you will probably want to run CryptPad with a reverse proxy in front to handle requests.

> **WARNING**: CryptPad cannot run in a subfolder. Make sure you configure your server to access it through the root domain or a subdomain.

We use [nginx](https://nginx.org), but you can use any similarly capable proxy software.

# nginx
[Example configuration](https://github.com/xwiki-labs/cryptpad/blob/master/docs/example.nginx.conf)

# Apache
[Example configuration](https://github.com/xwiki-labs/cryptpad/wiki/Apache]
See [#130](https://github.com/xwiki-labs/cryptpad/issues/130) for an example configuration file

# HAProxy
Please see [this pad](https://cryptpad.fr/pad/#/1/view/+w1PikU0S3W8FjL1xgMmYA/wC9fuWYiCRKdsurFLwsRtDyi28dbQUZ-kr7bYOmMQf0/)