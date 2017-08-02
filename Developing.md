If you would like to contribute to CryptPad, that's great! Here is everything you need to know to get you started.

# Running in DEV mode
Before you do anything, you'll want to make sure you run your instance in DEV mode. This will ensure your browser does not cache any files, allowing you to modify them freely.

To do this, simply export `DEV=1` before starting node:
```
DEV=1 node server
```

However, **do not enable this switch in production**. CryptPad is built with lots of small JavaScript libraries. To make them load faster, we apply an aggressive caching policy.

# Translating CryptPad
CryptPad is capable of running in multiple languages. If you would like to contribute, please see the [Translation guide](https://github.com/xwiki-labs/cryptpad/blob/master/customize.dist/translations/README.md).

# Executing tests
CryptPad comes with some tests you can run. Simply navigate to [`http://localhost:3000/assert/`](http://localhost:3000/assert/) replacing `localhost` with where your server is running and `3000` with the port you are running on.

If everything went well, you should see `20 / 20 tests passed.` appear after a second or so.

You can also use WebDriver to run this test automatically by running `TestSelenium.js` but you will need ChromeDriver installed. If you use OS X, you can do so with `brew install chromedriver`.