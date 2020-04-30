WBO is served at the domain root. If you want to serve it at a different location you can do so by using a reverse proxy. Below are two example configurations for nginx and Apache, assuming you run wbo on `localhost` at the default port 5001 and want to expose it at `/wbo`.

### Apache
```
RedirectMatch ^/wbo$ /wbo/

<Proxy http://localhost:5001>
    Allow from all 
</Proxy>

ProxyPass /wbo/ http://localhost:5001/
ProxyPassReverse /wbo/ http://localhost:5001/
ProxyPass /socket.io/ http://localhost:5001/socket.io/
ProxyPassReverse /socket.io/ http://localhost:5001/socket.io/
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
                proxy_pass      http://192.168.0.191:5001/$1;
        }

        location /wbo/socket.io {
                include proxy_headers.conf;
        
                proxy_pass      http://192.168.0.191:5001/socket.io;
        }
```