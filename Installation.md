The following installation guide is for Ubuntu 14.04.

```bash
sudo apt-get update  
sudo apt-get upgrade  
sudo apt-get install make unzip libkrb5-dev build-essential libssl-dev g++ git nginx mongodb-server graphviz pdftk default-jre nodejs nodejs-legacy npm   
sudo npm -g install forever   
```

## Install Apache FOP

More information on how to install Apache FOP can be found here: https://xmlgraphics.apache.org/fop/

```
wget http://apache.arvixe.com/xmlgraphics/fop/binaries/fop-2.1-bin.zip   
sudo unzip fop-2.1-bin.zip -d /opt   
sudo chmod a+x /opt/fop-2.1/fop    
```

## Configure NGINX

Create the needed configuration file.

```shell
sudo vim /etc/nginx/sites-available/logicpull.conf   
```

The following configuration is provided as an example. Modify it to fit your needs. For example, port numbers, server hosts, file directories will all need to be updated.

```
upstream nodejs {
    server 127.0.0.1:3000;
}

server {
    listen 80;
    charset utf-8;
    server_name 54.84.199.46;

    access_log /srv/www/LogicPull/logs/access.log;
    error_log /srv/www/LogicPull/logs/error.log info;

    gzip on;
    gzip_min_length 1000;
    gzip_vary on;
    gzip_comp_level 4;
    gzip_proxied any;
    gzip_types text/plain text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript text/x-javascript application/javascript;


    location / {
          proxy_pass  http://nodejs;
          proxy_set_header   Connection "";
          proxy_http_version 1.1;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection "upgrade";
    }

    location /public {
        alias /srv/www/LogicPull/public;
        expires max;
        access_log off;
        log_not_found off;
    }
}
```

Enable the configuration by symlinking it to the `sites-enabled` directory, and restart nginx.

```
sudo ln -sf /etc/nginx/sites-available/logicpull.conf /etc/nginx/sites-enabled/logicpull.conf   
sudo service nginx restart
```

## Install LogicPull

```
cd /srv/www   
git clone https://github.com/ChrisZieba/LogicPull.git   
cd /srv/www/LogicPull  
mkdir generated uploads logs generated/output generated/answers generated/tmp uploads/deliverables logs/forever public/javascripts/preload  
sudo chmod -R 755 public/ generated/ uploads/ logs/ 
touch logs/forever/outfile logs/forever/logfile logs/forever/errfile  
chmod a+w logs/forever/errfile logs/forever/logfile logs/forever/outfile  
npm install  
```

### Seed Database

The database seeding creates a user for the manager.

```
mongo LogicPull /srv/www/LogicPull/bin/db/init.js  
```

### Update the config

You need to update the `config.js` file.

### Start the server

The forever script runs the application as if it were a daemon.

```
NODE_ENV=production forever -a -l /srv/www/LogicPull/logs/forever/logfile -o /srv/www/LogicPull/logs/forever/outfile -e /srv/www/LogicPull/logs/forever/errfile start /srv/www/LogicPull/LogicPull.js  
```
