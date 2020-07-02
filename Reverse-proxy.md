In production, you will probably want to run CryptPad with a reverse proxy in front to handle requests.

> **WARNING**: CryptPad cannot run in a subfolder. Make sure you configure your server to access it through the root domain or a subdomain.

We use [nginx](https://nginx.org), but you can use any similarly capable proxy software.

## nginx
[Example configuration](https://github.com/xwiki-labs/cryptpad/blob/master/docs/example.nginx.conf)

Note that the version of Nginx distributed by your operating system may not support websockets.
We recommend at least version `1.10.3`.

## Apache
[Example configuration](https://github.com/xwiki-labs/cryptpad/wiki/Apache)

See [#130](https://github.com/xwiki-labs/cryptpad/issues/130) for the discussion

## HAProxy
Please see [this pad](https://cryptpad.fr/pad/#/1/view/+w1PikU0S3W8FjL1xgMmYA/wC9fuWYiCRKdsurFLwsRtDyi28dbQUZ-kr7bYOmMQf0/)

## Traefik
Please refer to this [Docker guide](https://github.com/xwiki-labs/cryptpad/wiki/Docker-(with-Nginx-and-Traefik)) for an example of how to properly configure Traefik to work with Cryptpad (including the sandbox subdomain).

## Lighttpd
Please refer to this [wiki page](https://github.com/xwiki-labs/cryptpad/wiki/Lighttpd) for an example of how to serve CryptPad with Lighttpd.
