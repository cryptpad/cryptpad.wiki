If you would like to contribute to CryptPad, that's great!

Before you get started we recommend that you reach out to the developers or the community to check that:

1. your idea is compatible with the project's goals
2. your approach is likely to be merged into the core repository
3. somebody else isn't already actively working on a solution

By doing so you can avoid duplicating work or submitting a PR that is not likely to be merged.

You can reach out by creating an issue for the feature you'd like to propose, or drop by our public Matrix/IRC channel (#cryptpad on Freenode).

Releases are present on the [`main`](https://github.com/xwiki-labs/cryptpad/tree/main) branch, whereas development occurs mainly on the [`staging`](https://github.com/xwiki-labs/cryptpad/tree/staging) branch. **Pull requests should be made against `soon`**.

# Running in DEV mode
Before you do anything, you'll want to make sure you run your instance in DEV mode. This will ensure your browser does not cache any files, allowing you to modify them freely.

To do this, simply start the server using:
```
npm run dev
```

However, **do not enable this switch in production**. CryptPad is built with lots of small JavaScript libraries. To make them load faster, we apply an aggressive caching policy.

# Translating CryptPad
CryptPad is capable of running in multiple languages. If you would like to contribute, please see the [Translation guide](https://github.com/xwiki-labs/cryptpad/blob/main/customize.dist/translations/README.md).

# Running the linter
So you've just finished working on that sweet new feature, or added some CSS flare. Great! Before you submit anything, please make sure to run the linter.

```
npm run lint
```

It will check for basic mistakes and ensure the code is (somewhat) consistent.
