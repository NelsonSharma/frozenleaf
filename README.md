# Installation

This guides contains instructions to self-host FrozenLeaf (a frozen version of overleaf) locally and/or on the internet with full latex functionality using nginx reverse proxy. A frozen version of `sharelatex:6.1.1` image with full latex installed in it is available at [here on docker-hub](https://hub.docker.com/r/qpdbdbqp/sharelatex).

## Clone Repository

Clone the repo

```sh
git clone https://github.com/NelsonSharma/frozenleaf.git && cd frozenleaf
```

## (optional) Configuration

* Mainly, change the file `config/variables.env`, it contains environment variables loaded into the docker container.

* Optionally, in the file `config/overleaf.rc`, you can change the default IP(`127.0.0.1`) and PORT(`9345`).

* Do not change the `config/version` file. This installation is frozen to that version.


## Launch app 

After setting the configuration files, launch overleaf:

```sh
bin/up
```

Wait for it to pull required images from docker-hub

After the app launches, visit http://127.0.0.1:9345/launchpad to create an admin account, and then login using http://127.0.0.1:9345/login 

To stop the app use:

```sh
bin/stop
```

At this point the app is ready to be used. 

Rest of the following configurations are optional.

---

---

---

## Launch with `systemd`

Add the following service file

```sh
[Unit]
Description=frozen-leaf
After=network.target
Requires=network.target
Requires=docker.service
After=docker.service

[Service]
Type=simple
# required - specify the path to base directory
WorkingDirectory=/full/path/to/frozenleaf
# working directory should be set for `bin/up` and `bin/stop` to work
ExecStart=/full/path/to/frozenleaf/bin/up
ExecStop=/full/path/to/frozenleaf/bin/stop
TimeoutStopSec=60
KillMode=process
Restart=no
# (optional) specify a user and group, by default launches as root
# User=???
# Group=???


[Install]
WantedBy=multi-user.target
```


## Reverse Proxy

Use nginx reverse proxy for https, set the following in `variables.env` file. It assumes that you have `nginx` running and an SSL certificate issued already which is configured to be used in `/etc/nginx/nginx.conf`.

Make following changes to `variables.env`
```
OVERLEAF_BEHIND_PROXY=true
OVERLEAF_SECURE_COOKIE=true
OVERLEAF_SITE_URL=https://overleaf.example.com
```

Create a config on nginx

```

server {

    listen 443 ssl;
    server_name overleaf.example.com; # Matches OVERLEAF_SITE_URL in variables.env


    # SSL for HTTPS (use LetsEncrypt to get a certificate)
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem; 
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_session_cache    shared:SSL:50m;
    ssl_session_timeout  1h;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305';
    ssl_prefer_server_ciphers on;

    proxy_http_version 1.1;
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade           $http_upgrade;
    proxy_set_header Connection        "upgrade";

    location / {
        proxy_pass http://127.0.0.1:9345; # Matches OVERLEAF_PORT in overleaf.rc

    }
}
```

## Users

If you invite other users to join your server, you can do so from admin dashboard in the app. However, there is no way to check how many users are currently registered on the server. To check this you must query the mongo container directly as follows:

- open a shell in mongo container 
```sh
docker exec -it mongo mongosh
```

- list databases
```sh
show dbs
```

- use sharelatex database
```sh
use sharelatex
```

- check users using one the following commands:

```sh
db.users.find({}, {email:1, first_name:1, last_name:1}).pretty()
db.users.find({}, {email:1, _id:0})
db.users.countDocuments()
```

## Backups

create backup of all projects of all users

```sh
bin/docker-compose exec sharelatex /bin/bash -ce "source /etc/container_environment.sh && cd /overleaf/services/web && node modules/server-ce-scripts/scripts/export-user-projects.mjs --export-all --output-dir=/var/lib/overleaf"
```

create backup of all projects of a single user (replace `$1` with user-id)

```sh
bin/docker-compose exec sharelatex /bin/bash -ce "source /etc/container_environment.sh && cd /overleaf/services/web && node modules/server-ce-scripts/scripts/export-user-projects.mjs --user-id $1 --output=/var/lib/overleaf/$1.zip"
```

both of the above commands will produce a zip file containing the projects and will be located inside the `data/overleaf` folder. These projects can be imported to other FrozenLeaf and OverLeaf instances.

---
