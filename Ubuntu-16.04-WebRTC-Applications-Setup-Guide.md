# Ubuntu 16.04 WebRTC Applications Setup Guide

## Nginx

Configuration stored in `/etc/nginx/sites-available/default`:

```
server {
  listen 80      default_server;
  listen 443 ssl default_server;

  ssl_certificate     <PATH TO CRT FILE>;
  ssl_certificate_key <PATH TO KEY FILE>;

  root /home/webrtc/webrtc-test-app/build;

  index index.html index.htm index.nginx-debian.html;

  server_name _;

  location /api {
    rewrite /api(.*) $1  break;

    client_max_body_size        10m;
    client_body_buffer_size     128k;

    proxy_pass                  http://127.0.0.1:3000;
    proxy_buffer_size           4k;
    proxy_buffers               4 32k;
    proxy_busy_buffers_size     64k;
    proxy_connect_timeout       90;
    proxy_read_timeout          90;
    proxy_redirect              off;
    proxy_send_timeout          90;
    proxy_set_header            Host $host;
    proxy_set_header            X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header            X-Real-IP $remote_addr;
    proxy_temp_file_write_size  64k;
  }

  location /socket.io {
    proxy_pass                  http://127.0.0.1:3000;
    proxy_http_version          1.1;
    proxy_set_header            X-Real-IP $remote_addr;
    proxy_set_header            X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header            Upgrade $http_upgrade;
    proxy_set_header            Connection "upgrade";
    proxy_set_header            Host $host;
    proxy_redirect              off;
  }

  location / {
    try_files $uri $uri/ /index.html;
  }
}
```

## MongoDB

### Installation

    apt install mongodb

### Configuration

Configuration stored in `/etc/mongodb/conf`:

    dbpath=/var/lib/mongodb
    logpath=/var/log/mongodb/mongodb.log
    logappend=true
    bind_ip=127.0.0.1
    port=27017
    journal=true

### Systemd Control

    systemctl [start|restart|stop|status] mongodb

## Coturn

### Installation

Prebuild `coturn` package doesn't have `mongodb` support, so we'll build and install it manualy.

Installing build dependencies:

    apt install build-essential libssl-dev libevent-dev libmongoc-dev libbson-dev

Getting sources

    wget 'http://turnserver.open-sys.org/downloads/v4.5.0.5/turnserver-4.5.0.5.tar.gz'

Building `coturn`

    tar -xzf turnserver-4.5.0.5.tar.gz
    cd turnserver-4.5.0.5.tar.gz
    ./configure
    make install

### Configuration

Adding user:

    addgroup --system turnserver
    adduser --system --home / --shell /bin/false --no-create-home --ingroup turnserver --disabled-password --disabled-login --gecos "turnserver daemon" turnserver

Provide separate log directory:

    mkpath /var/log/turnserver
    chown -R turnserver:turnserver /var/log/turnserver

Configuration stored in `/etc/turnserver.conf`:

    listening-port=3478
    tls-listening-port=5349
    listening-ip=<PUBLIC IP HERE>
    fingerprint
    lt-cred-mech
    mongo-userdb="mongodb://127.0.0.1:27017/coturn"
    realm=goalkeeper.rocks
    cert=<PATH TO CRT FILE>
    pkey=<PATH TO KEY FILE>
    no-cli
    log-file=/var/log/turnserver/turnserver.log
    pidfile="/var/tmp/turnserver.pid"
    verbose

### Database Initialization

Create database schema by executin in `coturn` source directory:

    turndb/schema.mongo.sh "127.0.0.1:27017"

Create users for accessing TURN service:

    /usr/local/turnadmin --a -J "mongodb://127.0.0.1:27017" -u webrtc -r goalkeeper.rocks -p <PASSWORD STRING HERE>
    /usr/local/turnadmin --A -J "mongodb://127.0.0.1:27017" -u webrtc-admin -r goalkeeper.rocks -p <PASSWORD STRING HERE>

### Systemd Control

Create `systemd` unit `/etc/systemd/system/turnserver.service`

```
[Unit]
Description=Coturn STUN/TURN Service
After=network.target

[Service]
User=turnserver
ExecStart=/usr/local/bin/turnserver -c /etc/turnserver.conf
Restart=on-abort

[Install]
WantedBy=multi-user.target
```

Now `coturn` can be controlled with:

    systemctl [start|restart|stop|status] turnserver

## WebRTC Test Service

Application configuration stored in `app/config/config.json`

```
{
  "db": {
    "connection": "mongodb://127.0.0.1:27017",
    "name": "webrtc_test_db",
    "options": {
      "server": {
        "socketOptions": {
          "keepAlive": 1
        }
      }
    }
  }
}
```

## WebRTC Test Application

Application configuration stored in `app.config.json`:

```
{
  "apiUrl": "https://www.goalkeeper.rocks/api",
  "wsUrl": "https://www.goalkeeper.rocks",

  "mediaConstraints": {
    "audio": true,
    "video": {
      "width": {
        "ideal": 1280,
        "max": 1920
      },
      "height": {
        "ideal": 720,
        "max": 1080
      },
      "facingMode": "user",
      "frameRate": {
        "ideal": 24,
        "max": 30
      }
    }
  },

  "peerConnectionConfig": {
    "iceServers": [
      {
        "urls": "stun:<PUBLIC IP HERE>:3478"
      },
      {
        "urls": "turn:<PUBLIC IP HERE>:3478",
        "username": "webrtc",
        "credential": "<TURN SERVICE USER PASSWORD HERE>"
      }
    ]
  }
}
```
