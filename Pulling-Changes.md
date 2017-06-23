* ssh into server (hkn.eecs.umich.edu)
* sudo su hkn
* cd /home/hkn
* source new_venv/bin/activate
* cd new-hkn-website/src
* git pull
* python manage.py migrate
* python manage.py collectstatic
* exit
* sudo systemctl restart hkn