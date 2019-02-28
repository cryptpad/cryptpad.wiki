# Getting Started with Cryptpad and Docker
*The following text can be used as a follow-along guide to set up Cryptpad with Docker. It starts from the very beginning (pulling the Cryptpad image) and ends with the fundamental configurations needed for running a production instance (including setting up the sandbox origin).*

Table of Contents
=================

  * [Some Preliminary Assumptions](#some-preliminary-assumptions)
  * [The First Build and Run](#the-first-build-and-run)
  * [Proxying and SSL/TLS](#proxying-and-ssltls)
    * [Configuring Nginx](#configuring-nginx)
      * [Generating SSL/TLS Certiicates](#generating-ssltls-certificates)
      * [Editing `docker-compose.yml`](#editing-docker-composeyml)
    * [Configuring Traefik](#configuring-traefik)
  * [Customizing Cryptpad](#customizing-cryptpad)
    * [Editing `data/customize/config.js`](#editing-datacustomizeconfigjs)
    * [Editing `data/customize/application_config.js`](#editing-datacustomizeapplication_configjs)
  * [Maintenance](#maintenance)
  * [Wrapping Up](#wrapping-up)

## Some Preliminary Assumptions
The examples below assume you are:
1. Using the Docker Cryptpad image directly linked in the Cryptpad repo, which you can find more information about here https://github.com/xwiki-labs/cryptpad/blob/master/docs/cryptpad-docker.md. 
2. Setting up Cryptpad behind a reverse proxy. They cover configuration of both Nginx and Traefik.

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
-v $PWD/data/customize:/cryptpad/customize \
-v $PWD/data/files:/cryptpad/datastore \
-v $PWD/data/blob:/cryptpad/blob \
-v $PWD/data/blobstage:/cryptpad/blobstage \
-v $PWD/data/pins:/cryptpad/pins \
-v $PWD/data/tasks:/cryptpad/tasks \
-v $PWD/data/block:/cryptpad/block \
-p 3000:3000 --name cryptpad xwiki/cryptpad
```
* At this point, you should have a running Cryptpad container listening on port 3000, tied to the host also at 3000. 
* The `-v` option in the `run` command tells Docker we would like to create and map the local and container directory pair that follows. These directories and their contents will persist even if we stop or completely remove the container. Upon first run, Cryptpad will copy all the resources from `customize.dist` into the `customize` directory. We will then be able to use the resources to (you guessed it) customize our Cryptpad instance. 
* If you run `ls -al` you should see the `./data` folder has been created. If you run `ls -al data/` you should also see that it has been populated.
* Running `docker ps -a` will show you all your containers, including Cryptpad (which should be running). You can view its logs by running `docker logs cryptpad`, though as of now they will probably be rather empty. You can stop the container with `docker stop cryptpad` and remove it with `docker rm cryptpad`.
* Also, if necessary, you can `sh` into the container like so: 

```
$ docker exec -it cryptpad sh
/cryptpad # 
```

## Proxying and SSL/TLS
*The examples below will first cover configuring Nginx and then Traefik. The choice of which to use is up to you; however, in my experience Traefik is generally more convenient for a dynamic environment (such as those that containers tend to create).*

### Configuring Nginx
* Below is our Nginx configuration for our Cryptpad instance, adapted heavily from the one here: https://github.com/xwiki-labs/cryptpad/blob/master/docs/example.nginx.conf, with some minor adjustments. 
* It can be easily adopted for your use case, as the only parts you would probably want / need to change are the `server_name` and `ssl` path values.
* The fundamental idea is that the nginx file should be configured to route two hosts (eg sandbox.example.net, cryptpad.example.net) to the same docker instance.

```
map $http_upgrade $connection_upgrade {
	default upgrade;
	'' close;
}

upstream docker-cryptpad {
	server cryptpad:3000;
}

server {
    listen 443 ssl http2;
    server_name cryptpad.example.net sandbox.example.net;

    ssl_certificate         /home/cryptpad/.acme.sh/cryptpad.example.net/fullchain.cer;
    ssl_certificate_key     /home/cryptpad/.acme.sh/cryptpad.example.net/cryptpad.example.net.key;
    ssl_trusted_certificate /home/cryptpad/.acme.sh/cryptpad.example.net/ca.cer;

    ssl_dhparam /etc/nginx/dhparam.pem;
    ssl_session_timeout 5m;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # omit SSLv3 because of POODLE
    # ECDHE better than DHE (faster)  ECDHE & DHE GCM better than CBC (attacks on AES)  Everything better than SHA1 (deprecated)
    ssl_ciphers 'ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA';
    ssl_prefer_server_ciphers on;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options nosniff;
    # add_header X-Frame-Options "SAMEORIGIN";

    root /home/cryptpad/cryptpad;
    index index.html;
    error_page 404 /customize.dist/404.html;

    if ($args ~ ver=) {
        set $cacheControl max-age=31536000;
    }
    # Will not set any header if it is emptystring
    add_header Cache-Control $cacheControl;

    set $styleSrc   "'unsafe-inline' 'self' cryptpad.example.net";
    set $scriptSrc  "'self' sandbox.example.net";
    set $connectSrc "'self' https://cryptpad.example.net wss://cryptpad.example.net https://api.cryptpad.example.net wss://cryptpad.example.net cryptpad.example.net blob: cryptpad.example.net";
    set $fontSrc    "'self' data: cryptpad.example.net";
    set $imgSrc     "data: * blob:";
    set $frameSrc   "'self' sandbox.example.net blob:";
    set $mediaSrc "* blob:";
    set $childSrc "https://cryptpad.example.net";
    set $workerSrc "https://cryptpad.example.net";

    set $unsafe 0;
    if ($uri = "/pad/inner.html") { set $unsafe 1; }
    if ($uri = "/sheet/inner.html") { set $unsafe 1; }
    if ($uri = "/common/onlyoffice/web-apps/apps/spreadsheeteditor/main/index.html") { set $unsafe 1; }
    if ($host != sandbox.example.net) { set $unsafe 0; }
    if ($unsafe) {
        set $scriptSrc "'self' 'unsafe-eval' 'unsafe-inline' cryptad.example.net";
    }
    add_header Content-Security-Policy "default-src 'none'; child-src $childSrc; worker-src $workerSrc; media-src $mediaSrc; style-src $styleSrc; script-src $scriptSrc; connect-src $connectSrc; font-src $fontSrc; img-src $imgSrc; frame-src $frameSrc;";

    location ^~ /cryptpad_websocket {
        proxy_pass http://docker-cryptpad;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # WebSocket support (nginx 1.4)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection upgrade;
    }

    location ^~ /customize.dist/ {
        # This is needed in order to prevent infinite recursion between /customize/ and the root
    }
    location ^~ /customize/ {
        rewrite ^/customize/(.*)$ $1 break;
        try_files /customize/$uri /customize.dist/$uri;
    }

    location = /api/config {
        proxy_pass http://docker-cryptpad;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location ^~ /block/ {
        add_header Cache-Control max-age=0;
        try_files $uri =404;
    }

    location ^~ /blob/ {
        add_header Cache-Control max-age=31536000;
        try_files $uri =404;
    }

    location ^~ /datastore/ {
        add_header Cache-Control max-age=0;
        try_files $uri =404;
    }

    location ~ ^/(register|login|settings|user|pad|drive|poll|slide|code|whiteboard|file|media|profile|contacts|todo|filepicker|debug|kanban|sheet)$ {
        rewrite ^(.*)$ $1/ redirect;
    }

    try_files /www/$uri /www/$uri/index.html /customize/$uri;
}
```
*Note: this configuration is currently tested and working with the `nginx-amplify` image, though it should also work with standalone nginx. If you need assistance on setting up the nginx-amplify container (such as writing the `docker-compose.yml` or getting it to talk with the Cryptpad container), you can reach out to me. In an effort to try to keep the material here more Cryptpad-focused, such parts are omitted.*

* ### Generating SSL/TLS Certificates
	* You may perform this step however you typically perform certificate creation, such as using `certbot` (Let's Encrypt) and creating the initial certificates manually.
 		* Or, if you want something like an in-between, you can explore this option, which runs certbot in its own container via a shell script that you can schedule with `cron`: https://blog.virtualzone.de/2017/02/using-lets-encrypt-eff-certbot-nginx-docker.html
	* If running nginx in a container, note where the certificates are stored and make sure to include this location as a volume (that also maps to the location you define in your nginx config file, eg. `-v ./ssl/certs:/etc/letsencrypt/`) when running the container.

* ### Editing `docker-compose.yml`
	* Cryptpad ships with an example `docker-compose.yml` and we don't have to change much:
		* We remove the labels for Traefik, since we're using Nginx.
		* We define the Docker network we want to use, called `proxy`, which you must create via the command line first with `docker network create proxy` and include in the `docker-compose.yml` file for `nginx-amplify` the same way. This is important, as it allows the two containers to talk to each other.
		* We define the exposed port, 3000.
  
```
version: '3'

services:
  cryptpad:
    build:
      context: .
      args:
        - VERSION=${VERSION}
    image: "xwiki/cryptpad:${VERSION}"
    hostname: cryptpad
    restart: always
    environment:
      - USE_SSL=${USE_SSL}
      - STORAGE=${STORAGE}
      - LOG_TO_STDOUT=${LOG_TO_STDOUT}
    volumes:
      - ./data/files:/cryptpad/datastore:rw
      - ./data/customize:/cryptpad/customize:rw
      - ./data/pins:/cryptpad/pins:rw
      - ./data/blob:/cryptpad/blob:rw
      - ./data/blobstage:/cryptpad/blobstage:rw
      - ./data/tasks:/cryptpad/tasks:rw
      - ./data/block:/cryptpad/block:rw
    networks:
      - proxy
    expose:
      - 3000
    container_name: cryptpad

networks:
  proxy:
    external:
      name: proxy
```
*Note: the environment variables above are defined in a file named `.env`, which Cryptpad also provides. You may wish to edit the values; however, the defaults should be fine for most.*
* Great. At this point, if you haven't already, stop and remove the previous running instance of your Cryptpad container. Now, making sure you're in the directory with the above `docker-compose.yml` file (should be the directory you git clone'd earlier), run `docker-compose up -d`, which will create and run your container according to the parameters defined above. 
	* Now, if your nginx proxy is also running and configured correctly (along with SSL/TLS), you should be able to navigate to `https://cryptpad.example.net` and interact with your running instance. However, we still have some crucial settings to configure. Stop the running container and continue on (skipping to 'Customizing Cryptpad').
  
### Configuring Traefik
* If you would prefer to use Traefik for your proxying / routing and SSL/TLS start by setting up your environment appropriately (Note: these examples will be purposefully brief, if you want more details, information, options, etc. refer to Traefik's official online documentation at https://docs.traefik.io/):

```
$ mkdir traefik && cd traefik
$ wget https://raw.githubusercontent.com/containous/traefik/master/traefik.sample.toml
$ mv traefik.sample.toml traefik.toml
$ touch acme.json && chmod 600 acme.json
```
* This created a traefik directory for you to work in, downloaded Traefik's official sample configuration file and created and applied the appropriate permissions to the file `acme.json`, which Traefik will use to store certificates. Alternatively, you can use a KV store.
* Now, let's make the necessary edits to our traefik.toml:

```
[...]
[entryPoints]
    [entryPoints.http]
    address = ":80"
        [entryPoints.http.redirect]
        entryPoint = "https"
    [entryPoints.https]
    address = ":443"
    [entryPoints.https.tls]

[retry]

[acme]
email = "email@example.net"
storage = "acme.json"
entryPoint = "https"
onHostRule = true
[acme.httpChallenge]
entryPoint = "http"
[...]
```

* Here, we configured for http requests to automatically be redirected to https. Then, we set up the acme client, which will use the recommended http challenge for obtaining valid certificates. More information and configuration options can be found in the Traefik docs.
* Now that we have our environment and configuration set, let's create our `docker-compose.yml` file for Traefik. We will configure it to use the network `proxy`, which should be created via the command line with `docker network create proxy` prior to starting the container:

```
version: '3'

services:
  traefik:
    image: traefik
    command: --docker
    restart: always
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./traefik/traefik.toml:/traefik.toml
      - ./traefik/acme.json:/acme.json
    ports:
      - 80:80
      - 443:443
    networks:
      - proxy
    container_name: traefik

networks:
  proxy:
    external: true
```
* Okay, that's all it took to configure our proxy. Now all that remains is editing our cryptpad's `docker-compose.yml` file so everything is routed properly:

```
version: '3'

services:
  cryptpad:
    build:
      context: .
      args:
        - VERSION=${VERSION}
    image: "xwiki/cryptpad:${VERSION}"
    hostname: cryptpad
    restart: always
    labels:
      - traefik.backend=cryptpad
      - traefik.frontend.rule=Host:sandbox.example.net,cryptpad.example.net
      - traefik.frontend.passHostHeader=true
      - traefik.docker.network=proxy
      - traefik.port=3000
    environment:
      - USE_SSL=${USE_SSL}
      - STORAGE=${STORAGE}
      - LOG_TO_STDOUT=${LOG_TO_STDOUT}
    volumes:
      - ./data/files:/cryptpad/datastore:rw
      - ./data/customize:/cryptpad/customize:rw
      - ./data/pins:/cryptpad/pins:rw
      - ./data/blob:/cryptpad/blob:rw
      - ./data/blobstage:/cryptpad/blobstage:rw
      - ./data/tasks:/cryptpad/tasks:rw
      - ./data/block:/cryptpad/block:rw
    networks:
      - proxy
    expose:
      - 3000
    container_name: cryptpad

networks:
  proxy:
    external: true
```
*Note: the environment variables above are defined in a file named `.env`, which Cryptpad also provides. You may wish to edit the values; however, the defaults should be fine for most.*
* Most of this is pretty standard. The main piece to understand is that we created a frontend routing rule `traefik.frontend.rule=Host:sandbox.example.net,cryptpad.example.net` that tells Traefik to forward any request to `sandbox.example.net` or `cryptpad.example.net` to this container, which we labeled as `traefik.backend=cryptpad`.
* With that, you should be able to run `docker-compose up -d` in both your Traefik and Cryptpad directories and then navigate to `https://cryptpad.example.net` to access your instance over SSL/TLS. However, we still have some crucial settings to configure. Stop the running container and continue on.

## Customizing Cryptpad
*Now, we can finally start customizing the Cryptpad instance itself, which will involve editing a few key configuration files (provided by Cryptpad).*

### Editing `data/customize/config.js`
* The `data/customize/config.js` file is one of the application's two main configuration files. Here you will be able to configure how much storage is allocated for each user, what kind of storage method is used, whether you want users to be able to donate to the developers, and more. The basic options to set, though, are as follows.
* First, set the domain value to your chosen domain name. Also, create a new variable to store our sandbox domain name: 
  
```
  var _domain = 'https://cryptpad.example.net/';
  var safeDomain = 'https://sandbox.example.net/'
```

* Next, restrict most `contentSecurity` and `padContentSecurity` sources (besides media) to be loaded from the domain or safeDomain. Remove the insecure websockets directives(`ws://`) and restrict the secure ones to our domain value.

```
[...]
    contentSecurity: [
        "default-src 'none'",
        "style-src 'unsafe-inline' 'self'" + domain,
        "script-src 'self' " + safeDomain,
        "font-src 'self' data:" + domain,

        /*  child-src is used to restrict iframes to a set of allowed domains.
         *  connect-src is used to restrict what domains can connect to the websocket.
         *
         *  it is recommended that you configure these fields to match the
         *  domain which will serve your CryptPad instance.
         */
        "child-src" + domain,
        // IE/Edge
        "frame-src 'self' " + safeDomain + " blob:",
        "media-src * blob:",

        /*  this allows connections over secure or insecure websockets
            if you are deploying to production, you'll probably want to remove
            the ws://* directive, and change '*' to your domain
         */
        "connect-src 'self' https://crytpad.example.net wss://crytpad.example.net https://api.crytpad.example.net wss://crytpad.example.net crytpad.example.net blob: crytpad.example.net",

        // data: is used by codemirror
        "img-src data: * blob:",

        // for accounts.cryptpad.fr authentication and pad2 cross-domain iframe sandbox
        "frame-ancestors *",
        "worker-src" + domain,
    ].join('; '),

    // CKEditor requires significantly more lax content security policy in order to function.
    padContentSecurity: [
        "default-src 'none'",
        "style-src 'unsafe-inline' 'self'" + domain,
        // Unsafe inline, unsafe-eval are needed for ckeditor :(
        "script-src 'self' 'unsafe-eval' 'unsafe-inline'" + domain,
        "font-src 'self' data:" + domain,

        /*  See above under 'contentSecurity' as to how these values should be
         *  configured for best effect.
         */
        "child-src" + domain,
        // IE/Edge
        "frame-src 'self' " + safeDomain + " blob:",

        // see the comment above in the 'contentSecurity' section
        "connect-src 'self' https://crytpad.example.net wss://crytpad.example.net https://api.crytpad.example.net wss://crytpad.example.net crytpad.example.net blob: crytpad.example.net",

        // (insecure remote) images are included by users of the wysiwyg who embed photos in their pads
        "img-src * blob:",
[...]
```
* Now, since we've set up a sandbox domain, we can comment out `httpSafePort` and set `httpSafeOrigin`:

```
// httpSafePort: 3001,
[...]
httpSafeOrigin: safeDomain,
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
* After following these examples, you should have a running and functional Cryptpad-Docker instance, reachable via `https://cryptpad.example.net`. If you run into trouble, post in the Matrix Cryptpad room, as I'm most easy to get a hold of there. 
* Also, if you have recommendations, improvements, etc. please change as you see fit. I am neither an expert at JS nor Docker, just someone that likes both enough to spend time trying to figure things out. 
* Finally, keep an eye out for updates, as the Cryptpad team does publish new releases rather regularly. The `data/` folder is ignored by git by default, so you don't have to worry about a `git pull` deleting your configs. However, you should either create a backup, add necessary files to `.gitignore`, or follow something like the following procedure if you've made edits outside the `data/` directory: 
1. `git fetch` to download updates from the repository
2. `git status` to check which files you've modified
3. `git stash` to stash your modifications
4. `git checkout TAG_NAME` to use the tagged code
5. `git stash pop` to attempt to merge your modifications