WBO is served at the domain root by default. If you want to expose it at a subpath, configure both WBO and your reverse proxy for the public path.

For example, if WBO runs on `localhost` port `5001` and should be exposed at `/wbo`, start WBO with:

```bash
WBO_BASE_PATH=/wbo npm start
```

The `WBO_BASE_PATH` value is the public path seen by browsers. It keeps generated links and cookies scoped to `/wbo`.

WBO supports both common proxy styles:

- **Prefix-stripping proxy**: the proxy receives `/wbo/...` and forwards `/...` to WBO.
- **Non-stripping proxy**: the proxy receives `/wbo/...` and forwards `/wbo/...` to WBO.

Choose one style and keep it consistent. The examples below assume the public path is `/wbo`.

## Prefix-stripping proxy

### Apache

First, you'll need to enable some apache modules : 

```bash
sudo a2enmod rewrite proxy proxy_wstunnel proxy_http
```

Then add the following to your apache configuration, in 
`/etc/apache2/sites-enabled/yoursite.conf` :

```apache
<Proxy http://localhost:5001>
	Allow from all
</Proxy>
RedirectMatch ^/wbo$ /wbo/
RewriteEngine On
RewriteCond %{HTTP:Connection} Upgrade [NC]
RewriteCond %{HTTP:Upgrade} websocket [NC]
RewriteRule /wbo/(.*) ws://localhost:5001/$1  [P,L]
ProxyPass /wbo/ http://localhost:5001/
ProxyPassReverse /wbo/ http://localhost:5001/
```

### Nginx

**proxy_headers.conf:**

```
proxy_set_header  X-Real-IP $remote_addr;
proxy_set_header  X-Forwarded-For $remote_addr;
proxy_set_header  X-Forwarded-Proto $scheme;
proxy_set_header  X-Forwarded-Host $http_host;
proxy_set_header  Host $host;

proxy_http_version  1.1;
proxy_set_header    Upgrade $http_upgrade;
proxy_set_header    Connection $connection_upgrade;
```

Add this to your **nginx.conf** in the server block you want to use.
```
        location /wbo {
                include proxy_headers.conf;
        
                rewrite ^/wbo/(.*) /$1 break;
                proxy_pass      http://localhost:5001/;
        }

        location /wbo/socket.io {
                include proxy_headers.conf;
        
                proxy_pass      http://localhost:5001/socket.io;
        }
```

## Non-stripping proxy

In this mode, WBO receives the `/wbo` prefix. This is useful when you want a simpler proxy rule and let WBO handle the configured base path.

### Apache

```apache
<Proxy http://localhost:5001>
	Allow from all
</Proxy>
RedirectMatch ^/wbo$ /wbo/
RewriteEngine On
RewriteCond %{HTTP:Connection} Upgrade [NC]
RewriteCond %{HTTP:Upgrade} websocket [NC]
RewriteRule /wbo/(.*) ws://localhost:5001/wbo/$1  [P,L]
ProxyPass /wbo/ http://localhost:5001/wbo/
ProxyPassReverse /wbo/ http://localhost:5001/wbo/
```

### Nginx

```nginx
        location = /wbo {
                return 301 /wbo/;
        }

        location /wbo/ {
                include proxy_headers.conf;

                proxy_pass      http://localhost:5001;
        }
```
