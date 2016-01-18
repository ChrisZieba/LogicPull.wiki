Installation steps for Ubuntu 14.04

```
sudo apt-get update  
sudo apt-get upgrade  
sudo apt-get install make unzip libkrb5-dev build-essential libssl-dev g++ git nginx mongodb-server graphviz pdftk openjdk-7-jdk nodejs nodejs-legacy npm   
sudo npm -g install forever   
wget http://apache.arvixe.com/xmlgraphics/fop/source/fop-2.1-src.zip   
sudo unzip fop-2.1-src.zip -d /opt   
sudo chmod a+x /opt/fop-2.1/fop    
```

Create the nginx conf for LogicPull

```
sudo vim /etc/nginx/sites-available/logicpull.conf   
```

```
#Sample config file for nginx 
#Varnish handles any SSL redirection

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
    gzip_comp_level 6;
    gzip_proxied any;
    gzip_disable "msie6";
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

    location /srv/www/LogicPull/public {
        alias /srv/www/LogicPull/public;
        expires max;
        access_log off;
        log_not_found off;
    }
}

```

```
sudo ln -sf /etc/nginx/sites-available/logicpull.conf /etc/nginx/sites-enabled/logicpull.conf  
```

### Install LogicPull

cd /srv/www   
git clone https://github.com/ChrisZieba/LogicPull.git   
cd /srv/www/LogicPull  
mkdir generated uploads logs generated/output generated/answers generated/tmp uploads/deliverables logs/forever public/javascripts/preload  
sudo chmod -R 755 public/  
touch logs/forever/outfile logs/forever/logfile logs/forever/errfile  
chmod a+w logs/forever/errfile logs/forever/logfile logs/forever/outfile  
npm install  

mongo LogicPull /srv/www/LogicPull/bin/db/init.js  

### Update the config

### Start the server

NODE_ENV=production forever -a -l /srv/www/LogicPull/logs/forever/logfile -o /srv/www/LogicPull/logs/forever/outfile -e /srv/www/LogicPull/logs/forever/errfile start /srv/www/LogicPull/LogicPull.js  

