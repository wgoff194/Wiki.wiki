## AutoSSL
#### Cloudflare to work with cPanel AutoSSL
Set to off:
* Always use HTTPS
* Redirect all requests with scheme "http" to "https". This applies to all http requests to the zone.
#### Rule 1
##### cPanel (COMODO)
```
http://*domain.com/.well-known/pki-validation/*
SSL: off
Automatic HTTPS rewrites: off
```
##### let's encyrypt
```
http://*domain.com/.well-known/acme-challenge/*
SSL: off
Automatic HTTPS rewrites: off
```
#### Rule 2
```
http://*domain.com/*
Always use HTTPS
```