Followed this Digital Ocean guide: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04

history:

```
501  sudo add-apt-repository ppa:certbot/certbot
  502  sudo apt-get update
  503  sudo apt-get install python-certbot-nginx
  504  sudo vim /etc/nginx/sites-available/default
  505  ls /usr/share/doc/nginx-doc/examples/
  506  cat /etc/nginx/conf.d/redirect.conf
  507  sudo vim /etc/nginx/sites-available/default
  508  cat /etc/nginx/sites-enabled/clhenrick.io
  509  cat /etc/nginx/sites-enabled/ten-and-taller.clhenrick.io
  510  sudo vim /etc/nginx/sites-available/default
  511  sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default-backup
  512  sudo touch /etc/nginx/sites-available/default-ssl
  513  sudo vim /etc/nginx/sites-available/default-ssl
  514  sudo cp /etc/nginx/sites-available/default-ssl /etc/nginx/sites-available/default
  515  sudo nginx -t
  516  sudo service nginx reload
  517  sudo certbot --nginx -d clhenrick.io -d www.clhenrick.io
```

server config:

```
$ cat /etc/nginx/sites-available/default

server {

    root /usr/share/nginx/html;
    index index.html index.htm;

    server_name clhenrick.io www.clhenrick.io;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /doc/ {
        alias /usr/share/doc/;
        autoindex on;
        allow 127.0.0.1;
        allow ::1;
        deny all;
    }
}
```

In the `_config.yml` set `url: 'https://clhenrick.io'`