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
# cp /home/django/project/ssh/id_rsa /home/django/.ssh/id_rsa
# cp /home/django/project/ssh/id_rsa.pub /home/django/.ssh/id_rsa.pub
#
# sudo systemctl restart gunicorn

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
# ============ Ajouter (avant le "sudo systemctl restart gunicorn") :
# pip install -r /home/django/project/Vacances/api/requirements.txt 
```

Redémarrer le serveur (en le faisant crash (`top`, chercher le PID de `tail`, `sudo kill [PID]`))

# Serveur NGINX (serveur web)
`nano /home/django/project/nginx.conf`

============ Ajouter :
======================== OLD (nginx.conf.old) ============================================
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

======================== NEW (nginx.conf.new) (version actuelle) ============================================

```nginx
server {
    listen 81;
    server_name  _;

    # Vuejs
    root   /home/django/project/Vacances/frontend/dist;
    # De base c'était : root   /home/django/.project-default/frontend/dist;

    location / {
        index  index.html;
        try_files $uri $uri/ index.html /index.html;
    }
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    # Django
    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
    location /static/ {
        alias /home/django/project/Vacances/api/static/;
        # De base c'était : alias /home/django/.project-default/backend/static/;
    }
}
```

copier le .env du front:
```bash
cd /home/django/project/Vacances/frontend

cp .env.example .env

nano .env
```

```ini
VITE_DATABASE_SERVER_NAME = "https://vacances.k8s.ing.he-arc.ch"
# Compatible qu'avec la 2eme version de nginx.conf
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
WorkingDirectory=/home/django/project/Vacances/api # Dossier avec manage.py # Par défaut : WorkingDirectory=/home/django/.project-default/backend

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
# # ALLOWED_HOSTS=vacances.k8s.ing.he-arc.ch,api-vacances.k8s.ing.he-arc.ch

# (on met les 2 allowed host pour supporter les 2 versions nginx au cas ou)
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

Redémarer gunicorn :
```bash
sudo systemctl restart gunicorn
```

# Ajouter le CSS de la page admin

```bash
cd /home/django/project/Vacances/api/
python manage.py collectstatic
```

# Finalisation

Pour s'assurer que tout marche correctement, redémarrer le serveur.

```bash
top
[Chercher le PID de "tail"]
sudo kill [PID]
```

et s'assurer que les pages sont accessibles :
- https://vacances.k8s.ing.he-arc.ch/
- https://api-vacances.k8s.ing.he-arc.ch/


# MaJ Manuel du site
    
```bash
cd /home/django/project/Vacances
git pull

# Si des changements ont été fait sur la base de données
cd /home/django/project/Vacances/api
python manage.py migrate
python manage.py loaddata pokemon_data.json # Seed


# Est-ce requis ?
sudo systemctl restart gunicorn
sudo service nginx restart

# Et pour finir, mettre à jour les pages VueJS
cd /home/django/project/Vacances/frontend
npm run build
```

# Problèmes rencontrés

## SSH
Pour pouvoir se connecter en SSH au serveur, il faut que les clés aient le nom `id_rsa` et `id_rsa.pub` (ou `id_ed25519` et `id_ed25519.pub`)

Ces fichiers doivent être dans le dossier `~/.ssh/`

Si ce n'est pas le cas, ssh ne trouvera pas les clés.

Il peut également être nécessaire de retirer les entrées actuelles liées au serveur sur le fichier `...../.ssh/known_hosts`
## Page admin "Internal Server Error"
Si la page admin de l'API n'est pas accessible, le problème vennait du package "tzdata" qui ne s'installait pas correctement.

![](Screen/2023-02-28-16-56-26.png)

Le fichier requirements.txt spécifiait que ce package devait être installé que sur windows
(généré automatiquement avec `pipenv`)
```bash
tzdata==2022.7 ; sys_platform == 'win32'
```

La correction pour que ça marche sur linux est de retirer le `; sys_platform == 'win32'`

ou l'installer manuellement sur le serveur
```bash
pip install tzdata
```
