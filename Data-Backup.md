CryptPad stores user data on the file system rather than a relational database. We have made some effort to migrate various directories into a single `./data/` directory, however, it is challenging to do so without causing confusion and difficulty for admins of existing instances.

The paths to different types of data are configurable via `cryptpad/config/config.js`. If you wish to back up or migrate your instance, first consult this file to see where your instance writes its data.

Next, search for and backup or migrate the following directories:

- `data/`
- `datastore/`
- `block/`
- `blob/`
- `pins/`
- `tasks/`
- `logs/`

You may also back up configurations and customizations:
- `config/config.js`
- `customize/` or `customize.dist` if you have made modifications directly to CryptPad's source tree
