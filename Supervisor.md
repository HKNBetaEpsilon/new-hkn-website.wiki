**Supervisor has been replaced by [[Systemd]].  Please see updated information on that wiki page. This one remains just in case.**

Supervisor is what runs the production Python webapp for HKN, which nginx then forwards requests to. It is configured at `/etc/supervisor/conf.d`.

The configuration is fairly straightforward. Supervisor can be controlled by running `sudo supervisorctl`. Make sure to set up the program to run as the HKN user, and that all permissions on the directory gunicorn is running in are correct and owned by the HKN user.

```
davadria@hkn:/etc/supervisor/conf.d$ cat hkn.conf
[program:hkn]
command=/home/hkn/venv/bin/gunicorn -b localhost:9001 hknWebsiteProject.wsgi:application
autorestart=unexpected
stdout_logfile=/var/log/hkn.stdout
stdout_logfile_maxbytes=500MB
stdout_logfile_backups=10
stderr_logfile=/var/log/hkn.stderr
stderr_logfile_maxbytes=500MB
stderr_logfile_backups=10
directory=/home/hkn/new-hkn-website/src
autostart=true
autorestart=true
user=hkn
```