There are many clientside configuration options available in `/customize.dist/application_config.js`.

To customize your CryptPad instance, we recommend making a new `customize` directory adjacent to the existing `customize.dist`.
Rather than editing `customize.dist/application_config.js`, we recommend you make a copy of the original file in _customize_, and edit that.

## config.availablePadTypes

This is an array of the various editors you'd like to make available to your users.
The app menu (found in the toolbar throughout CryptPad) is populated from this list.

## config.registeredOnlyTypes

Another array of application names.
This configures additional app names which should be displayed in the app menu only if the user is logged in.

## config.notificationTimeout

Some actions in CryptPad cause a notification to pop up on the bottom-left corner of the screen.
This value sets the time (in milliseconds) before it goes away

## config.disableUserlistNotifications

The notifications mentioned above are displayed whenever a user joins a editing session.
If you would prefer that your instance does not display these notifications, set this to `true`.

## config.hideLoadingScreenTips

While CryptPad apps are loading, the loading screen features a randomly chosen _tip_ about how to use CryptPad.
If you would prefer that your instance does not display tips, set this to `true`.

## config.enablePinning

CryptPad features a _pinning_ system, wherein registered users keep the server informed about which channels they would like the server to preserve.
The server maintains a directory of each user's logs (`cryptpad/pins`), and uses those logs to calculate how much of a user's quota has been used.

If you want to disable pinning, set this value to `false`.
This flag was used when pinning was first developed, and hasn't been thoroughly tested in some time.
If you find any issues please create an issue on our tracker.

## config.whiteboardPalette

The Whiteboard application features a color palette populated by a list of hex color codes.
You can provide your own default palette here.

## config.enableTemplates

CryptPad's template feature allows registered users to create pads in their **Templates** directory, in their CryptDrive.
When creating a new pad of that type, users are asked whether they'd like to use one of their templates for its initial content.

To disable template functionality, set this to `false`.

## config.enableHistory

History mode allows users to step back through a pad's list patches, and view the pad at various points in its history.
To disable history functionality, set this to `false`.

## config.loginSalt

CryptPad's registration process transforms a user's username and password into a stream of bytes using the **Scrypt** _password based key derivation function_.
Since Scrypt's algorithm is deterministic, it is possible to create a lookup table of inputs to the algorithm, and its output.

To limit the efficacy of [Rainbow tables](https://en.wikipedia.org/wiki/Rainbow_table), we recommend you configure your CryptPad instance to have a custom `loginSalt` value.
This will make it such that a lookup table generated for another CryptPad instance will not be effective when employed against your users.
Set it to any string.

## config.badStateTimeout

If CryptPad's synchronization algorithm does not function correctly for the configured amount of time (in milliseconds), it will abort the session.

## config.applicationsIcon

This is a dictionary of classes to be applied to icons for each application type, in menus, and in your drive.
Currently, we use [Font Awesome](http://fontawesome.io/icons/).
You can change this string to the classes listed on Font Awesome's website to use that instead.

## config.displayCreationScreen

We are developing a screen which provides options for creating a new pad.
To use this experimental feature, you can set this to `true`.

We will make this the default behaviour in the future.
If you prefer not to have a creation screen, you can set this to false.


## config.customizeShareOptions

**Warning** this is still an experimental API, and it is very likely to break.

If this entry has a function for a value, it will be used to populate the _share menu_ found in the toolbar of most of our applications.

At the top of your `application_config.js`, change the `define` call such that it loads `hyperscript`.


```
define([
    '/common/hyperscript.js'
], function (f) {
    config = {};

/*  ...
    The rest of your config here...
*/

});
```

Below, implement your function...


```
    config.customizeShareOptions = function (hashes, options, config) {
        if (config.type === 'FILE') {
            // this is being called from the /file/ app
            // if we don't want to do anything to that menu
            // just return
            return;
        }

        // suppose we want to share the read-only link on twitter...

        var twitter = h('a', {
            title: 'Share the read-only link on Twitter',
        }, [
            h('span.fa.fa-twitter'),
            'Share on Twitter'
        ]);

        twitter.onclick = function () {
            var link = config.origin + config.pathname + '#' + hashes.viewHash;
            // share the link to Twitter...
        };

        // let's separate our menu from the default actions with a divider
        options.push(h('hr')); // add an HR element to the menu
        options.push(twitter);
    };
```

