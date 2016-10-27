* ssh into server
* sudo su hkn
* cd /home/hkn/new-hkn-website/src
* git pull
* python manage.py migrate
* python manage.py collectstatic
* exit
* sudo supervisorctl restart hkn