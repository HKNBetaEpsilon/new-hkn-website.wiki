* ssh into server (hkn.eecs.umich.edu)
* sudo su hkn
* cd /home/hkn
* source /venv/bin/activate
* cd new-hkn-website/src
* git pull
* python manage.py migrate
* python manage.py collectstatic
* exit
* sudo supervisorctl restart hkn