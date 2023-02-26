# WIP

****** CMD ******
```bash
ssh django@157.26.64.211 -p30343

cd /home/django/project/
mkdir ssh
ssh-keygen
# Sauver dans :
/home/django/project/ssh/id_rsa

nano custom-start.sh
# ============ Ajouter :
# sudo systemctl restart gunicorn
#
# cp /home/django/project/ssh/. /home/django/.ssh -r

cd ./ssh
cp ./ /home/django/.ssh -r

cat ./id_rsa.pub
```

----->>> Copier la sortie


****** GITHUB ******

https://github.com/HE-Arc/Vacances/settings/keys/new

Ajouter les données :
- Title : Django Server
- Key : [COLLER Le RSA Obtenu précédement]
- Allow Write Access ----> Desactivé


****** CMD ******
```bash

cd /home/django/project/

git clone git@github.com:HE-Arc/Vacances.git

# S'il y a une demande d'ajout de la clé de Github :
yes

cd /home/django/project/Vacances

# NodeJS
cd frontend/

npm install

npm run build

# Django
cd /home/django/project

nano custom-start.sh
# ============ Ajouter :
# pip install -r /home/django/project/Vacances/api/requirements.txt
```

Redémarrer le serveur (en le faisant crash (`top`, chercher le PID de `tail`, `sudo kill [PID]`))

# Serveur NGINX (serveur web)
`nano /home/django/project/nginx.conf`

============ Ajouter :
```
# Django
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /static/ {
        alias /home/django/project/Vacances/api/static/; # De base c'était : alias /home/django/.project-default/backend/static/;
    }
}

# Vuejs
server {
    listen 81;
    server_name  _;
    root   /home/django/Vacances/frontend/dist; #  de base c'était : root   /home/django/.project-default/frontend/dist;
    location / {
        index  index.html;
        try_files $uri $uri/ index.html /index.html;
    }
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }
}
```

sudo service nginx restart


---->>>> Le serveur (partie front) est accessible
- https://vacances.k8s.ing.he-arc.ch/


# Configuration Gunicorn (serveur python)
`nano /home/django/project/gunicorn.conf`

```ini
[Unit]
Description=GUnicorn wsgi service

[Service]
User=django
Group=www-data
WorkingDirectory=/home/django/project/Vacances/api/ # Dossier avec manage.py # Par défaut : WorkingDirectory=/home/django/.project-default/backend

ExecStart=/bin/sh -c "/usr/local/bin/gunicorn -w 3 vacances.wsgi" # "vacances" == dossier avec settings.py # Par défaut : ExecStart=/bin/sh -c "/usr/local/bin/gunicorn -w 3 project.wsgi"
Restart=always

[Install]
WantedBy=multi-user.target
```

*** Dans le projet ****
```bash
cd /home/django/project/Vacances/api/vacances
cp .env.example .env

nano .env

# Modifier le fichier ".env" :
# DEBUG=False
# ALLOWED_HOSTS=api-vacances.k8s.ing.he-arc.ch
```

`sudo systemctl restart gunicorn`

(J'ai redem le serveur pour être sur)

---->>>> Le serveur (partie back) est accessible
- https://api-vacances.k8s.ing.he-arc.ch/

# Base de données

```bash
# Obtenir nos identifiants
sudo su

cat /root/config-mount/postgres-host ; echo
cat /root/config-mount/postgres-database ; echo
cat /root/config-mount/postgres-user ; echo
cat /root/config-mount/postgres-port ; echo
cat /root/secret-mount/postgres-password ; echo

exit # Quitter le mode root

# Les mettres dans le fichier ".env"
nano /home/django/project/Vacances/api/vacances/.env
```

```ini
# On utilise la base de données Postgres
DB_ENGINE=django.db.backends.postgresql

# Les valeurs obtenues via les "cat" précédents
DB_NAME=vacances
DB_HOST=postgres-service
DB_USER=vacances
DB_PORT=5432
DB_PASSWORD=[COPIER LE MOT DE PASSE]
```

# ACTIONS A FAIRE MANUELLEMENT SUR LE SERVEUR
```bash
# Créer la base de données
cd /home/django/project/Vacances/api
python manage.py migrate

# Seed
python manage.py loaddata pokemon_data.json


# Créer un super utilisateur
python manage.py createsuperuser --email admin@example.com --username admin
admin # Password
admin # Password confirmation
yes # Bypass security "The password is too similar to the username / too short / too common.
```
