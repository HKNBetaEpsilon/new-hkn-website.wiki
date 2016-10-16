Nginx configuration is in `/etc/nginx`. There are two folders `sites-available`, and `sites-enabled`. To enable/disable a site, create/delete a symlink pointing to the relevant configuration file in `sites-available` from `sites-enabled`.

```
davadria@hkn:/etc/nginx$ ls -lh sites-available/
total 8.0K
-rw-r--r-- 1 root root 2.6K Mar  4  2014 default
-rw-r--r-- 1 root root 1.2K Mar  8  2016 hkn
davadria@hkn:/etc/nginx$ ls -lh sites-enabled/
total 0
lrwxrwxrwx 1 root root 30 Mar  8  2016 hkn -> /etc/nginx/sites-available/hkn
```

Since the HKN website is a Python application, we set up nginx to forward all HTTP requests to the Python application. The setup is Internet -> nginx (Port 80/443) -> Python (listening on localhost:9001).

```
# Actual webserver

resolver 141.212.2.81 8.8.4.4 8.8.8.8;

# Where the Python app is listening
upstream app_hkn {
        server 127.0.0.1:9001;
}

# Redirect port 80 (HTTP) to port 443 (HTTPS)
server {
    listen       80  default_server;
    server_name  hkn.eecs.umich.edu;
    return       302 https://hkn.eecs.umich.edu$request_uri;
}

# Forward HTTPS requests to the Python app.
server {
        listen 443 ssl;
        server_name hkn.eecs.umich.edu;

        # SSL configuration, matching the Mozilla "intermediate strength" configuration.
        # If you modify this file in the future, use SSL Labs and Mozilla guidelines to
        # figure out what ciphers to use, etc.
        include /etc/nginx/ssl_params;
        
        # We get an SSL certificate through Michigan for free. This certificate was valid
        # for 3 years when we got it. Keep the permissions on the /etc/nginx/ssl folder
        # strict (e.g. owned by root and unreadable and unwriteable by everyone else).
        ssl_certificate /etc/nginx/ssl/hkn.eecs.umich.edu.cert.chain;
        ssl_certificate_key /etc/nginx/ssl/hkn.eecs.umich.edu.key;

        # This is the full trust chain for our certificate. It's the HKN certificate
        # concatenated with the intermediate certificate that issued ours. This gets
        # sent to clients that connect over HTTPS.
        ssl_trusted_certificate /etc/nginx/ssl/hkn.eecs.umich.edu.trust.chain;

        
        access_log /var/log/nginx/hkn.log;

        # This allows uploads of big photos
        client_max_body_size 10M;

        # HSTS
        # This commits HKN to using HTTPS as long as this header is served, plus one year.
        add_header Strict-Transport-Security max-age=15768000;

        # Pass result to Python
        location / {
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_set_header Host $http_host;
                proxy_pass http://app_hkn;
                proxy_redirect off;
                proxy_http_version 1.1;
        }
}
```

You can start and stop nginx by running `sudo service nginx stop` and `sudo service nginx start`, etc.