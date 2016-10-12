# Nginx Server Configuration

    server {
      listen 80 default_server;
      listen 443 ssl default_server;
      
      ssl_certificate /etc/nginx/ssl/goalkeeper.rocks.crt;
      ssl_certificate_key /etc/nginx/ssl/goalkeeper.rocks.key;
      
      root /home/webrtc/webrtc-test-app/build;
      
      index index.html index.htm index.nginx-debian.html;
      
      server_name _;
      
      location /api {
        rewrite /api(.*) $1  break;
        proxy_pass                 http://127.0.0.1:3000;
        proxy_redirect             off;
        proxy_set_header           Host      $host;
        proxy_set_header           X-Real-IP    $remote_addr;
        proxy_set_header           X-Forwarded-For    $proxy_add_x_forwarded_for;
        client_max_body_size       10m;
        client_body_buffer_size    128k;
        proxy_connect_timeout      90;
        proxy_send_timeout         90;
        proxy_read_timeout         90;
        proxy_buffer_size          4k;
        proxy_buffers              4 32k;
        proxy_busy_buffers_size    64k;
        proxy_temp_file_write_size 64k;
      }

      location /socket.io {
        proxy_pass                 http://127.0.0.1:3000;
        proxy_set_header           X-Real-IP $remote_addr;
        proxy_set_header           X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_http_version         1.1;
        proxy_set_header           Upgrade $http_upgrade;
        proxy_set_header           Connection "upgrade";
        proxy_set_header           Host $host;
        proxy_redirect             off;
      }

      location / {
        try_files $uri $uri/ /index.html;
      }
    }
