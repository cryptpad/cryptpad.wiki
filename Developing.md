If you would like to contribute to CryptPad, that's great! Here is everything you need to know to get you started.

**Before you make a pull request, please make sure you have read and signed the [Commons Management Agreement](https://www.clahub.com/agreements/cjdelisle/cryptpad).**

Releases are present on the [`master`](https://github.com/xwiki-labs/cryptpad/tree/master) branch, whereas development occurs mainly on the [`staging`](https://github.com/xwiki-labs/cryptpad/tree/staging) branch.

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

# Running the linter
So you've just finished working on that sweet new feature, or added some CSS flare. Great! Before you submit anything, please make sure to run the linter.

```
npm run lint
```

It will check for basic mistakes and ensure the code is (somewhat) consistent.