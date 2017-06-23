The server is controlled with systemd, which replaces supervisor. It runs the server app with gunicorn, which nginx then forwards requests to.

The configuration is found in hkn.service, located in /etc/systemd/system/. Make sure that the user is set to hkn, and that all of the active directory and permissions are correct.
The contents are as follows:
    [Unit]
    Description=hkn server daemon
    After=network.target
    
    [Service]
    user=hkn
    WorkingDirectory=/home/hkn/new-hkn-website/src
    ExecStart=/home/hkn/new_venv/bin/gunicorn -b localhost:9001 hknWebsiteProject.wsgi:application

    [install]
    WantedBy=multi-user.target

To view the standard output and other logging information, use the journalctl utility.