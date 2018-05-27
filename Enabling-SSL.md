Followed this Digital Ocean guide: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04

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

output from let's encrypt:

```
Congratulations! You have successfully enabled https://clhenrick.io and
https://www.clhenrick.io

You should test your configuration at:
https://www.ssllabs.com/ssltest/analyze.html?d=clhenrick.io
https://www.ssllabs.com/ssltest/analyze.html?d=www.clhenrick.io
-------------------------------------------------------------------------------

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/clhenrick.io/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/clhenrick.io/privkey.pem
   Your cert will expire on 2018-08-25. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot again
   with the "certonly" option. To non-interactively renew *all* of
   your certificates, run "certbot renew"
 - Your account credentials have been saved in your Certbot
   configuration directory at /etc/letsencrypt. You should make a
   secure backup of this folder now. This configuration directory will
   also contain certificates and private keys obtained by Certbot so
   making regular backups of this folder is ideal.
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le
```

In the `_config.yml` set `url: 'https://clhenrick.io'`