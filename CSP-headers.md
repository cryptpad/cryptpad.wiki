CryptPad is meant to be served using two domains:

1. The main domain by which users access your instance
2. A "sandbox" domain to which a set of restrictive _Content-Security Policy_ headers are applied.

The intent of this system is to limit the risk of _Cross-Site Scripting_ (XSS) vulnerabilities allowing attackers to leak user data. Sensitive computation (like the processing of cryptographic keys) is handled on the outer domain, while the user-interface is implemented on the inner domain.

The NGINX configuration file mentioned [in our reverse-proxy page](Reverse-proxy) includes the relevant headers to enable this sandboxing system, however, you must configure your instance correctly for it to be effective. You will need:

1. two domains, or one domain with a subdomain for the sandbox
2. to include both these domains in your `cryptpad/config/config.js` file
3. to generate an SSL certificate that is valid for both these domains
4. to correctly assign both domains to the relevant variables in the example NGINX config

Failure to do so may not sufficiently protect your users' information!

The development team is not aware of any third-party configuration file (Apache, HAProxy, Lighttpd) which correctly implements the recommended settings, so use them at your own (and your users') risk!

