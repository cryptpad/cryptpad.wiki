CryptPad takes an unusual approach to storing documents on the server.
As such, administrating its database requires that you understand a little bit about how files are stored.

## Understanding pad URLs

Everything that a client needs in order to interact with a CryptPad document is stored in its URL.

Let's look at an example:

https://cryptpad.fr/code/#/1/edit/ux7cTLdkhgUoTbMN-NLuvw/SohyLF7Lu6ProATIc-suV662/

Browsers do not send the information after the `#` symbol to the server when loading a page, so it's safe to encode private information there.

The information before the [octothorpe](https://en.wiktionary.org/wiki/octothorpe) tells your browser which server to connect to, and what resources to download.

For example, this part of the URL (`https://cryptpad.fr/code/`) tells the server you want to load the code editor.

The remaining information (`#/1/edit/ux7cTLdkhgUoTbMN-NLuvw/SohyLF7Lu6ProATIc-suV662/`) is handled with Javascript by your browser.

There are several pieces of information there, separated by slashes.


```
URL encoding version: 1
editor mode: edit
Channel id: ux7cTLdkhgUoTbMN-NLuvw
Encryption key: SohyLF7Lu6ProATIc-suV662
```

## What you need to know

* Each CryptPad document has information stored on the server in a location determined by the channel id
* The content of each document is encrypted using the encryption key, so that the server can't read it
* Clients send the channel id to the server to:
  * get the latest information about a pad
  * subscribe to ongoing updates while they are connected
  * modify the contents of the document
* each _channel_ is stored within its own file on the server
* each change to the document is encoded on a single line of that file

## Finding particular documents

It's possible to run code provided by the CryptPad server in your browser console.

To extract the channel id of a pad you have open, you can run this snippet:

```
require([
    "/common/common-hash.js"
], function (Hash) {
    var url = window.location.href;
    var password = "";
    var parsed = Hash.parsePadUrl(url);
    var secret = Hash.getSecrets(parsed.type, parsed.hash, password);
    console.log(secret.channel);
});
```

If you were to run this on the pad corresponding to the URL listed above, it would print `bb1edc4cb7648605284db30dfcd2eebf`.

The corresponding file would be stored on the server, in your CryptPad instance's directory, at `cryptpad/datastore/bb/bb1edc4cb7648605284db30dfcd2eebf.ndjson`.

## Administrating your database

If you want to fully remove a pad's content from your server, you can use the command above to find where it is located, and use a command from your operating system to delete it.

To completely remove all the pads from your server, you can delete the entire `cryptpad/datastore` folder.
The folder will be recreated the next time you launch the server.

To back up your database, you can make a copy of the entire folder, and store it on another hard drive.
Since the contents of all of the channels are encrypted, it is reasonably safe to back up to a cloud service without violating your users' privacy, though this will make metadata available.

## Advanced administration

In the event of a pad having become corrupted, it is possible to delete individual sets of changes from the server.

Once you have found the relevant channel, open it with a text editor.
Since each line of the file represents a set of changes sent by a user, if you delete particular lines from the file, those messages will no longer be sent to clients.
You will notice that the content of each line contains what seems to be random data: this is because all messages are encrypted by clients before being sent to the server.
This makes it difficult to determine which messages are responsible for making a pad unrecoverable by other means.

It is quite likely that deleting messages will cause the document to become unreadable.
If you know that the document was working until very recently, you can try removing the most recent messages a few at a time until the desired content is recovered.
Due to the high likelihood that this will make matters worse, we recommend that you back up any files prior to making manual modifications to them.

