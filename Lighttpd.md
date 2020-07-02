# Configuration example for Lighttpd

This example has been successfully tested for a CryptPad instance, over SSL only, served by Lighttpd (1.4.55_1), on FreeBSD 12.1.

## Prerequisite

**Mod_proxy** must be enabled. This is usually done by uncommenting the following line in modules.conf (usually in /usr/local/etc/lighttpd/ on FreeBSD) :
```
include "conf.d/proxy.conf"
```

**SSL certificates** are already in place (this part is not covered here and can easily be done with certbot or another acme-client).


## Mod_proxy configuration

Your proxy.conf file (usually found in /usr/local/etc/lighttpd/conf.d/proxy.conf on FreeBSD) should look like : 

```
#######################################################################
##
##  Proxy Module 
## --------------- 
##
## See https://redmine.lighttpd.net/projects/lighttpd/wiki/Docs_ModProxy
##
server.modules += ( "mod_proxy" )

##
## a value between 0 and 65535 to set the debug-level in the Proxy module.
## Currently only 0 and 1 are used. Use 1 to enable some debug output, 0 to
## disable it. 
##
#proxy.debug = 1

##  
## might be one of 'hash', 'round-robin' or 'fair' (default).
##  
#proxy.balance = "fair"
  
##
## Handle all jsp requests via 192.168.0.101
##
#proxy.server = ( ".jsp" =>
#                 ( "tomcat" =>
#                   (
#                     "host" => "192.168.0.101",
#                     "port" => 80
#                   )
#                 )
#               )

$HTTP["host"]              =~ "(^|www\.)mycryptpad_domain.com" {
        proxy.server  = ( "" => 
                ( "" => 
                        (
                         "host" => "127.0.0.1",
                         "port" => "3000" 
                        )
                )
        )
}

$HTTP["url"] =~ "^/cryptpad_websocket" {
    proxy.server = ( "" => ( ( "host" => "127.0.0.1", "port" => "3000" ) ) )
    proxy.header = ( "upgrade" => "enable" )
}

##
#######################################################################
```

The *mycryptpad_domain.com* (and subdomain) must be modified to fit your needs. If Lighttpd is used for a unique domain, inclusion in a $HTTP["host"]{} section is working but not needed. If you remove the inclusion (but keeping the configuration lines), Lighttpd will process all the requests trough the proxy.


## SSL Engine configuration

The SSL engine configuration is usually done in the main configuration file (usually found in /usr/local/etc/lighttpd/lighttpd.conf on FreeBSD). 

You SSL support section of the configuration file should look like this :

```
$SERVER["socket"] == ":443" {
     ssl.engine  = "enable"
     ssl.honor-cipher-order = "enable"
     ssl.cipher-list = "EECDH+AESGCM:AES256+EECDH:!SHA1"
     ssl.use-sslv2 = "disable"
     ssl.use-sslv3 = "disable"
     $HTTP["host"]              =~ "(^|www\.)mycryptpad_domain.com" {
        ssl.pemfile             = "/usr/local/etc/letsencrypt/live/www.mycryptpad_domain.com/web.pem" #example for a Letsencrypt certificate
        ssl.ca-file             = "/usr/local/etc/letsencrypt/live/www.mycryptpad_domain.com/chain.pem" #example for a Letsencrypt certificate
        proxy.server = ( "" => ( "" => ( "host" => "127.0.0.1", "port" => "3000")))
    }

}
```

Again, the *mycryptpad_domain.com* (and subdomain) must be modified to fit your needs. If Lighttpd is used for a unique domain, inclusion in a $HTTP["host"]{} section is working but not need. 
Lines about cipher and sslv2 or v3 usage give here a very strict and secure configuration. It can be adapted to your needs.


For a better SSL Configuration, you cal also add HSTS support and full HTTP to HTTPS redirection :

```
###SET_ENV module configuration to add HSTS support
$HTTP["scheme"] == "https" {
 setenv.add-response-header = (
    "Strict-Transport-Security" => "max-age=63072000; includeSubDomains; preload",
    "X-Frame-Options" => "DENY",
    "X-Content-Type-Options" => "nosniff"
 )
}

###And add HTTP to HTTPS redirection
$HTTP["scheme"] == "http" {
# capture vhost name with regex conditiona -> %0 in redirect pattern
# must be the most inner block to the redirect rule
    $HTTP["host"] =~ ".*" {
        url.redirect = (".*" => "https://%0$0")
    }

}
```


## Restart lighttpd

and enjoy !



## Useful ressources
If needed, refer to [official Lighttpd documentation](https://redmine.lighttpd.net/projects/lighttpd/wiki/tutorialconfiguration) for further informations.


