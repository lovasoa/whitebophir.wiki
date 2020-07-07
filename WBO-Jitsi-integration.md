# WBO-Jitsi integration

You can setup your [Jitsi Meet](https://meet.jit.si/) instance to be able to use WBO whiteboards right inside your Jitsi video conferences.
For more information on how to do so, see [jitsi/jitsi-meet#5295](https://github.com/jitsi/jitsi-meet/issues/5295).

## Setup
This setup is based on the normal [etherpad integration of Jitsi](https://github.com/jitsi/jitsi-meet/wiki/Etherpad-addition-example). So it also needs Etherpad to be installed and the plugin ep_draw added to etherpad but instead of running a ep_draw container we run WBO as the ep_draw backend.

After installing the ep_draw plugin add this to your etherpad configuration (`settings.json`)
```json
    "ep_draw":{
        "host": "wbo_host.tld"
    }
```

And on your WBO host (for nginx) you need to set:
```nginx
rewrite /d/(.*) /boards/$1 break;
```
## Reverse Proxy (NGINX) with WBO Docker Container

Save the following config snippet to a 'drawing.conf' or some name you like (in /etc/nginx/conf.d) or somewhere else. Take attention that you have to replace the port number.

```nginx
# Drawing with WBO
    
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_buffering off;
    proxy_set_header       Host $host;
    proxy_http_version  1.1;

    location ~ /tools/(.*) {
	rewrite ^/d/(.*) /$1 break;
	proxy_pass http://localhost:8042;
    }

    location ~ /d/(.*)/ {
        rewrite ^/d/(.*) /socket.io/$1 break;
        proxy_pass http://localhost:8042;
    	proxy_set_header    Upgrade $http_upgrade;
        proxy_set_header    Connection "upgrade";
    }
    
    location ~ /d {
	rewrite ^/d/(.*) /boards/$1 break;
	proxy_pass http://localhost:8042;
    }

    location = /socket.io/socket.io.js {
	proxy_pass http://localhost:8042/socket.io/socket.io.js;
    }

    location = /board.css {
	proxy_pass http://localhost:8042;
    }

    location ^~ /js/ {
	proxy_pass http://localhost:8042;
    }

    location = /polyfill.min.js {
	proxy_pass http://localhost:8042;
    }
```

Include it in your Jitsi Nginx Reverse Proxy config (not at the bottom, but after the first rules from jitsi (for example after BOSH, config.js or XMPP-Websockets location directives)

```nginx
include /etc/nginx/conf.d/drawing.conf
```

## Screenshots

Mobile | Desktop
---|---
![wbo jitsi mobile](https://user-images.githubusercontent.com/6527744/86601209-51215400-bfa1-11ea-90b9-b662362c019e.png) | ![JITSI WBO screenshot](https://user-images.githubusercontent.com/6527744/86601123-38b13980-bfa1-11ea-9e6e-ba36c29080f7.png)