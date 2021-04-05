**Warning! Outdated content. See https://github.com/xwiki-labs/cryptpad/issues/698**

If you are deploying CryptPad in a production environment, we recommend that you take the time to understand and correctly customize your server's [Content Security Policy headers](https://content-security-policy.com/).

Modern browsers use these headers to allow or deny actions from malicious clients which could compromise the confidentiality of your user's data. **CryptPad is built with the assumption CSP will be enabled.** (see [#97](https://github.com/xwiki-labs/cryptpad/issues/97))

These settings can be found in your configuration file in the  `contentSecurity` and `padContentSecurity` sections.