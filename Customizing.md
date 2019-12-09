There are a few ways to customize CryptPad to your liking.

# Configuration
There are plenty of configuration options. Please see the [example configuration](https://github.com/xwiki-labs/cryptpad/blob/master/config/config.example.js).

# `/customize/`
You may have noticed a folder called [`/customize.dist/`](https://github.com/xwiki-labs/cryptpad/tree/master/customize.dist). Files in this directory can be overridden by creating a file with an identical name and path at `/customize/`. The CryptPad web server will pick files from the latter first. Editing files will let you change the look and feel of CryptPad. Please note this is for advanced users only as it can result in incompatibilities with other code either when you edit the files or when you update to newer versions of the platform.

One easy place to get started is [`/customize/application_config.js`](Application-config).

# Translations
You can translate CryptPad into your own language. See the [translation guide](https://github.com/xwiki-labs/cryptpad/blob/master/customize.dist/translations/README.md), and once you're done we'd appreciate immensely if you could contribute it with a [pull request](https://github.com/xwiki-labs/cryptpad/compare)!
