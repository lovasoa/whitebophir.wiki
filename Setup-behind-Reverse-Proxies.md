WBO is served at the domain root by default. If you want to expose it at a subpath, configure both WBO and your reverse proxy for the public path.

For example, if WBO runs on `localhost` port `5001` and should be exposed at `/wbo`, start WBO with the environment variable `WBO_BASE_PATH=/wbo`.

The `WBO_BASE_PATH` value is the public path seen by browsers. It keeps generated links and cookies scoped to `/wbo`.

The reverse proxy must strip the public prefix before forwarding requests to WBO. In other words, browsers request `/wbo/...`, but WBO must receive `/...`.

The examples below assume the public path is `/wbo`.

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

Add this to your **nginx.conf** inside the `http` block:

```nginx
map $http_upgrade $connection_upgrade {
	default upgrade;
	'' close;
}
```

Then add this inside the `server` block:

```nginx
location = /wbo {
	return 301 /wbo/;
}

location /wbo/ {
	proxy_pass http://localhost:5001/;
	proxy_http_version 1.1;

	proxy_set_header Host $host;
	proxy_set_header X-Forwarded-Host $host;
	proxy_set_header X-Forwarded-Proto $scheme;
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

	proxy_set_header Upgrade $http_upgrade;
	proxy_set_header Connection $connection_upgrade;
}
```
