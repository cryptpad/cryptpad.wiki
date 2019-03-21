# Getting Started with Cryptpad and Docker
*The following text can be used as a follow-along guide to set up Cryptpad with Docker. It starts from the very beginning (pulling the Cryptpad image) and ends with the fundamental configurations needed for running a production instance (including setting up the sandbox origin).*

Table of Contents
=================

  * [Some Preliminary Assumptions](#some-preliminary-assumptions)
  * [The First Build and Run](#the-first-build-and-run)
  * [Proxying and SSL/TLS](#proxying-and-ssltls)
    * [Configuring Nginx](#configuring-nginx)
      * [Generating SSL/TLS Certiicates](#generating-ssltls-certificates)
      * [Using `docker-compose.yml`](#using-docker-composeyml)
  * [Customizing Cryptpad](#customizing-cryptpad)
    * [Editing `data/customize/config.js`](#editing-datacustomizeconfigjs)
    * [Editing `data/customize/application_config.js`](#editing-datacustomizeapplication_configjs)
  * [Maintenance](#maintenance)
  * [Wrapping Up](#wrapping-up)

## Some Preliminary Assumptions
The examples below assume you are:
1. Using the Docker Cryptpad image directly linked in the Cryptpad repo, which you can find more information about here https://github.com/xwiki-labs/cryptpad/blob/master/docs/cryptpad-docker.md. 
2. Setting up Cryptpad behind a reverse proxy. They cover configuration of Nginx.

With that out of the way, let's get started!

## The First Build and Run
* First, let's `git clone` the cryptpad project into our working directory:

```
$ git clone https://github.com/xwiki-labs/cryptpad.git
```
* Now build and run the project:

```
$ docker build -t xwiki/cryptpad .
[...]
$ docker run -d \
[...]
-p 3000:3000 --name cryptpad xwiki/cryptpad
```
* At this point, you should have a running Cryptpad container listening on port 3000, tied to the host also at 3000. 
* You will need to add `-v` options to the run to persist any storage. See the `docker-compose.yml` file in the main repo for volumes that need to be defined for persistent storage.
* Running `docker ps -a` will show you all your containers, including Cryptpad (which should be running). You can view its logs by running `docker logs cryptpad`, though as of now they will probably be rather empty. You can stop the container with `docker stop cryptpad` and remove it with `docker rm cryptpad`.
* Also, if necessary, you can `sh` into the container like so: 

```
$ docker exec -it cryptpad sh
/cryptpad # 
```

## Proxying and SSL/TLS
*The examples below will cover configuring Nginx.*

### Configuring Nginx
*  Adapted from the one here: https://github.com/xwiki-labs/cryptpad/blob/master/docs/example.nginx.conf, with some minor adjustments. 
* It can be easily adopted for your use case, as the only parts you would probably want / need to change are the `server_name` and `ssl` path values.
* The fundamental idea is that the nginx file should be configured to route two hosts (eg sandbox.example.net, cryptpad.example.net) to the same docker instance.

*Note: this configuration is currently tested and working with the `nginx-amplify` image, though it should also work with standalone nginx. In an effort to try to keep the material here more Cryptpad-focused, such parts are omitted.*

* ### Generating SSL/TLS Certificates
	* You may perform this step however you typically perform certificate creation, such as using `certbot` (Let's Encrypt) and creating the initial certificates manually.
 		* Or, if you want something like an in-between, you can explore this option, which runs certbot in its own container via a shell script that you can schedule with `cron`: https://blog.virtualzone.de/2017/02/using-lets-encrypt-eff-certbot-nginx-docker.html
	* If running nginx in a container, note where the certificates are stored and make sure to include this location as a volume (that also maps to the location you define in your nginx config file, eg. `-v ./ssl/certs:/etc/letsencrypt/`) when running the container.

* ### Using `docker-compose.yml`
	* Cryptpad ships with an example `docker-compose.yml` and can be run with `docker-compose up -d`
  
	* Now, if your nginx proxy is also running and configured correctly (along with SSL/TLS), you should be able to navigate to `https://cryptpad.example.net` and interact with your running instance. However, we still have some crucial settings to configure. Stop the running container and continue on (skipping to 'Customizing Cryptpad').
  
## Customizing Cryptpad
*Now, we can finally start customizing the Cryptpad instance itself, which will involve editing a few key configuration files (provided by Cryptpad).*

### Editing `data/customize/config.js`
* The `data/customize/config.js` file is one of the application's two main configuration files. Here you will be able to configure how much storage is allocated for each user, what kind of storage method is used, whether you want users to be able to donate to the developers, and more. The basic options to set, though, are as follows.
* First, set the domain value to your chosen domain name. Also, create a new variable to store our sandbox domain name: 
  
```
  var _domain = 'https://cryptpad.example.net/';
  var safeDomain = 'https://sandbox.example.net/'
```

* That's it for the base changes  to `data/customize/config.js`. However, feel free to configure it further to your group's needs. Next, we will edit Cryptpad's other main configuration file.

### Editing `data/customize/application_config.js`
* The `data/customize/application_config.js` file is Cryptpad's other main configuration file and is designed in a very clean way that allows for easy and quick, yet substantial changes to be made to how the application functions. 
* The default configurations are actually set in `www/common/application_config_internal.js`, so you need to open that file, find the configuration you wish to change, and then set it in `data/customize/application_config.js`.
* For example, to set a `salt` value that will be used when hashing user passwords, simply add the following:

```
define(['/common/application_config_internal.js'], function (AppConfig) {
    AppConfig.loginSalt = 'some_random_string';
    return AppConfig;
});
```

* That's it! You should explore `www/common/application_config_internal.js` for other options you may wish to change though. For example, you could use the provided user object loading hooks to require authentication before any use of pads with something like:

```
define(['/common/application_config_internal.js'], function (AppConfig) {
[...]
    AppConfig.beforeLogin = function(isLoggedIn, callback) {
        if (!isLoggedIn) {
            window.location = 'https://cryptpad.example.net/login';
        }
        callback();
    }; 
    return AppConfig;
});

```

* However, it should also be noted that for this particular example, beginning with release `2.15.0`, similar and more robust functionality can be achieved by simply setting the following key-value pair:

```
define(['/common/application_config_internal.js'], function (AppConfig) {
[...]
    AppConfig.registeredOnlyTypes =  ['drive', 'pad', 'code', 'slide', 'poll', 'kanban', 'whiteboard', 'file', 'todo', 'contacts'];
    return AppConfig;
});
```

## Maintenance
* In order to make sure files and accounts are deleted as expected (e.g., if a file isn't pinned and you have `inactiveTime` set in `config.js`, a user requests to delete their account, etc.) we recommend you set a cronjob that will run the various maintenance scripts on a regular basis. 

* First, create a file called `cryptpad-cron.sh` and add the following contents, substituting `container_name` with the name of your cryptpad container:

```
#!/bin/sh
cd /opt/cryptpad
docker exec container_name node expire-channels.js
docker exec container_name node delete-inactive.js
docker exec container_name node check-account-deletion.js
```

* Then, simply configure your crontab to run the script at your desired interval. We also output to a log file, like so:

```
0 4 * * 1 /opt/cryptpad/cryptpad-cron.sh 2>&1 >> /opt/cryptpad/cryptpad-cron.log
```

* That's it. Your cryptpad instance should now be automatically maintained at regular intervals! You may want to check the log file every now and then for any irregularities / if you run into issues. 

## Wrapping Up
* After following these examples, you should have a running and functional Cryptpad-Docker instance, reachable via `https://cryptpad.example.net`.
* Finally, keep an eye out for updates, as the Cryptpad team does publish new releases rather regularly. The `data/` folder is ignored by git by default, so you don't have to worry about a `git pull` deleting your configs. However, you should either create a backup, add necessary files to `.gitignore`, or follow something like the following procedure if you've made edits outside the `data/` directory: 
1. `git fetch` to download updates from the repository
2. `git status` to check which files you've modified
3. `git stash` to stash your modifications
4. `git checkout TAG_NAME` to use the tagged code
5. `git stash pop` to attempt to merge your modifications