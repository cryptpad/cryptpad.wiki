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
  * [Wrapping Up](#wrapping-up)

## Some Preliminary Assumptions
The examples below assume you are:
1. Using the Docker Cryptpad image directly linked in the Cryptpad in repo, which you can find more information about here https://github.com/xwiki-labs/cryptpad/blob/master/docs/cryptpad-docker.md. 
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
$ docker run -d -v $PWD/data/customize:/cryptpad/customize -v $PWD/data/files:/cryptpad/datastore -p 3000:3000 --name cryptpad xwiki/cryptpad
```
* At this point, you should have a running Cryptpad container listening on port 3000, tied to the host also at 3000. 
* The `-v ./data/customize:/cryptpad/customize` option in the `run` command tells Docker we would like to create and map the local directory `./data/customize` to the container directory `/cryptpad/customize`. This directory and its contents will persist even if we stop or completely remove the container. Upon first run, Cryptpad will copy all the resources from `customize.dist` into this directory. We will then be able to use the resources to (you guessed it) customize our Cryptpad instance.
* Similarly, the `-v ./data/files:/cryptpad/datastore` option in the `run` command tells Docker we would like to create and map the local directory `./data/files` to the container directory `/cryptpad/datastore`. This is where all the encrypted data of those who use the Cryptpad instance will be stored.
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
    listen 80;
    listen 443 ssl;

    server_name cryptpad.example.net www.cryptpad.example.net;

    ssl_certificate         /etc/letsencrypt/cryptpad.example.net/fullchain.pem;
    ssl_certificate_key     /etc/letsencrypt/cryptpad.example.net/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/cryptpad.example.net/cert.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options nosniff;
    # add_header X-Frame-Options "SAMEORIGIN";

    if ($args ~ ver=) {
        set $cacheControl max-age=31536000;
    }
    # Will not set any header if it is emptystring
    add_header Cache-Control $cacheControl;
    set $styleSrc   "'unsafe-inline' 'self'";
    set $scriptSrc  "'unsafe-inline' 'self'";
    set $connectSrc "'self' wss://cryptpad.example.net";
    set $fontSrc    "'self'";
    set $imgSrc     "data: * blob:";
    set $frameSrc   "'self' sandbox.example.net";

    if ($uri = /pad/inner.html) {
        set $scriptSrc "'self' 'unsafe-eval' 'unsafe-inline'";
    }
    add_header Content-Security-Policy "default-src 'none'; style-src $styleSrc; script-src $scriptSrc; connect-src $connectSrc; font-src $fontSrc; img-src $imgSrc; frame-src $frameSrc;";
    
    location / {
        proxy_redirect off;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host $server_name;

        proxy_pass http://docker-cryptpad;
    }

    location = /cryptpad_websocket {
        proxy_redirect off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
        # WebSocket support (nginx 1.4)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_pass http://docker-cryptpad/cryptpad_websocket;
    }

    location = /api/config {
       proxy_set_header X-Real-IP $remote_addr;
       proxy_set_header Host $host;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

       proxy_pass http://docker-cryptpad/api/config;
    }

    if ($scheme != "https") {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 80;
    listen 443 ssl;

    server_name sandbox.example.net www.sandbox.example.net;

    ssl_certificate         /etc/letsencrypt/sandbox.example.net/fullchain.pem;
    ssl_certificate_key     /etc/letsencrypt/sandbox.example.net/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/sandbox.example.net/cert.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options nosniff;
    # add_header X-Frame-Options "SAMEORIGIN";

    if ($args ~ ver=) {
        set $cacheControl max-age=31536000;
    }
    # Will not set any header if it is emptystring
    add_header Cache-Control $cacheControl;
    set $styleSrc   "'unsafe-inline' 'self'";
    set $scriptSrc  "'unsafe-inline' 'self'";
    set $connectSrc "'self' wss://cryptpad.example.net";
    set $fontSrc    "'self'";
    set $imgSrc     "data: * blob:";
    set $frameSrc   "'self' sandbox.example.net";

    if ($uri = /pad/inner.html) {
        set $scriptSrc "'self' 'unsafe-eval' 'unsafe-inline'";
    }
    add_header Content-Security-Policy "default-src 'none'; style-src $styleSrc; script-src $scriptSrc; connect-src $connectSrc; font-src $fontSrc; img-src $imgSrc; frame-src $frameSrc;";
    
    location / {
        proxy_redirect off;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host $server_name;

        proxy_pass http://docker-cryptpad;
    }

    location = /cryptpad_websocket {
        proxy_redirect off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
        # WebSocket support (nginx 1.4)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_pass http://docker-cryptpad/cryptpad_websocket;
    }

    location = /api/config {
       proxy_set_header X-Real-IP $remote_addr;
       proxy_set_header Host $host;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

       proxy_pass http://docker-cryptpad/api/config;
    }

    if ($scheme != "https") {
        return 301 https://$host$request_uri;
    }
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
* First, set the domain value to your chosen domain name. Also, create a new variable to store our sandbox domain name. Note that the space between the apostrophe and https is intentional for the `domain` variable: 
  
```
  var domain = ' https://cryptpad.example.net/';
  var safeDomain = 'https://sandbox.example.net/'
```

* Next, restrict most `contentSecurity` and `padContentSecurity` sources (besides media) to be loaded from the domain or safeDomain. Set the `script-src` value under `contentSecurity` to execute in-line scripts (required to use the safe domain). Remove the insecure websockets directives(`ws://`) and restrict the secure ones to our domain value.

```
[...]
    contentSecurity: [
        "default-src 'none'",
        "style-src 'unsafe-inline' 'self'" + domain,
        "script-src 'unsafe-inline' 'self'" + domain,
        "font-src 'self' data:" + domain,

        /*  child-src is used to restrict iframes to a set of allowed domains.
         *  connect-src is used to restrict what domains can connect to the websocket.
         *
         *  it is recommended that you configure these fields to match the
         *  domain which will serve your CryptPad instance.
         */
        "child-src blob:" + domain,
        // IE/Edge
        "frame-src blob: " + safeDomain,

        "media-src * blob:",

        /*  this allows connections over secure or insecure websockets
            if you are deploying to production, you'll probably want to remove
            the ws://* directive, and change '*' to your domain
         */
        "connect-src 'self' wss: blob:" + domain,

        // data: is used by codemirror
        "img-src 'self' data: blob:" + domain,

        // for accounts.cryptpad.fr authentication and pad2 cross-domain iframe sandbox
        "frame-ancestors *",
    ].join('; '),

    // CKEditor requires significantly more lax content security policy in order to function.
    padContentSecurity: [
        "default-src 'none'",
        "style-src 'unsafe-inline' 'self'" + domain,
        // Unsafe inline, unsafe-eval are needed for ckeditor :(
        "script-src 'self' 'unsafe-eval' 'unsafe-inline'" + domain,
        "font-src 'self'" + domain,

        /*  See above under 'contentSecurity' as to how these values should be
         *  configured for best effect.
         */
        "child-src" + domain,
        // IE/Edge
        "frame-src " + safeDomain,

        // see the comment above in the 'contentSecurity' section
         "connect-src 'self' wss:" + domain,

        // (insecure remote) images are included by users of the wysiwyg who embed photos in their pads
        "img-src * blob:",
[...]
```
* Now, since we've set up a sandbox domain, we can comment out `httpSafePort` and set `httpSafeOrigin`:

```
// httpSafePort: 3001,
[...]
httpSafeOrigin: "'" + safeDomain + "'"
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

## Wrapping Up
* After following these examples, you should have a running and functional Cryptpad-Docker instance, reachable via `https://cryptpad.example.net`. If you run into trouble, post in the Matrix Cryptpad room, as I'm most easy to get a hold of there. 
* Also, if you have recommendations, improvements, etc. please change as you see fit. I am neither an expert at JS nor Docker, just someone that likes both enough to spend time trying to figure things out. 
* Finally, keep an eye out for updates, as the Cryptpad team does publish new releases rather regularly. The `data/` folder is ignored by git by default, so you don't have to worry about a `git pull` deleting your configs. However, you should either `git stash` (and then `git stash pop` after the checkout) your `docker-compose.yml` file or create a backup.