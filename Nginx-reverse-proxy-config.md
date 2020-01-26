```
server {
    listen    80 ;
    listen    443 ssl http2;
    listen    [::]:80 ;
    listen    [::]:443 ssl http2;
    server_name  ri.mk;
    root /var/www/whatsoever;
    ssl_certificate /path/to/your/cert.crt
    ssl_certificate_key /path/to/your/key.key

	add_header Access-Control-Allow-Origin "*";
        add_header Access-Control-Allow-Methods 'GET, POST, OPTIONS';
        add_header Access-Control-Allow-Headers 'DNT,X-Mx-ReqToken,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Authorization';
location ^~/ws-tunnel/ {
    proxy_http_version 1.1;
    proxy_pass http://localhost:5001/;
	
    proxy_set_header Upgrade websocket;
	    proxy_set_header Connection upgrade;
    }
    location /ws-tunnel/monitor/ {
        proxy_redirect http://localhost:5001/ /ws-tunnel/;
	proxy_pass http://127.0.0.1:5001/monitor;
    }
    location /ws-tunnel/Monitor/ {
	proxy_redirect http://localhost:5001/ /ws-tunnel/;
	proxy_pass http://127.0.0.1:5001/Monitor/;
    }
}
```