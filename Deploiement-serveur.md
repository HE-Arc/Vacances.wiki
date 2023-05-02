> Les commandes sont à faire dans un terminal

> [**Chapitre de mise à jour manuelle du site sur le serveur**](#mettre-%C3%A0-jour-le-site-maj-manuelle)

# Connexion SSH

```bash
ssh django@157.26.64.211 -p30343
```

# Procédure de redémarrage du docker (serveur)

S'il faut faire redémarrer le docker du serveur, il faut faire les étapes suivantes :

```bash
# Rechercher le processus tail
top | grep tail
# ou simplement "top"

# Récupérer le PID du processus tail
# Exemple :  1234 tail

# Tuer le processus tail
sudo kill [PID]
# Exemple : sudo kill 1234
```

Ces actions vont faire crash le serveur, et le redémarrer automatiquement (peut nécessiter un peu de temps).

> Après le redémarrage, il faut supprimer les entrées SSH enregistrées sur la machine physique, et les ajouter à nouveau.
> Sous Windows : `C:\Users\[USER]\.ssh\known_hosts`

# Configuration du serveur

```bash
cd /home/django/project/

mkdir ssh
ssh-keygen
# Sauver dans :
#               /home/django/project/ssh/id_rsa

nano custom-start.sh
```
Ajouter dans le fichier :
```ini

cp /home/django/project/ssh/id_rsa /home/django/.ssh/id_rsa
cp /home/django/project/ssh/id_rsa.pub /home/django/.ssh/id_rsa.pub

sudo systemctl restart gunicorn
```

> Chaque fois que le serveur est redémarré, ses données SSH sont effacées. Là on les remets à chaque démarrage.
> On démarre également le serveur Gunicorn (serveur python)


> Soit on redémarre le serveur pour avoir les changements, soit on le fait manuellement :

```bash
cd /home/django/project/ssh
cp ./ /home/django/.ssh -r
``` 

# Configuration GitHub
Toujours dans le terminal du serveur :
```bash
cd /home/django/project/ssh

cat ./id_rsa.pub
# On copie la sortie, qu'on va coller dans Github
```

Sur **Github** :

https://github.com/HE-Arc/Vacances/settings/keys/new

Ajouter les données :
- Title : Django Server
- Key : [COLLER Le RSA Obtenu précédement]
- Allow Write Access ----> Desactivé

# Clonage du projet
Dans le terminal du serveur :
```bash
cd /home/django/project/

git clone git@github.com:HE-Arc/Vacances.git

# S'il y a une demande d'ajout de la clé de Github :
#            yes
```

# Configuration du dépôt cloné

## Dépendances
```bash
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
> Comme les dépendances python sont installées en dehors du dossier sauvegardé, il est nécessaire de les installer à chaque redémarrage du serveur. C'est pour ça qu'on les ajoute dans le fichier custom-start.sh

> Soit on redémarre le serveur pour installer les dépendances python, soit on le fait manuellement :

```bash
pip install -r /home/django/project/Vacances/api/requirements.txt

# Comme il y a eu des modification coté python, il faut redémarrer gunicorn
sudo systemctl restart gunicorn
```

## Partie front
copier le .env du front:
```bash
cd /home/django/project/Vacances/frontend

cp .env.example .env

nano .env
```

```ini
VITE_DATABASE_SERVER_NAME = "https://vacances.k8s.ing.he-arc.ch"
# Compatible qu'avec la 2eme version de nginx.conf

# Si on utilise la 1ere version, il faut mettre :
#    "https://api-vacances.k8s.ing.he-arc.ch"
```

## Partie back
```bash
cd /home/django/project/Vacances/api/vacances
cp .env.example .env

nano .env
```
```ini
DEBUG=False

ALLOWED_HOSTS=vacances.k8s.ing.he-arc.ch,api-vacances.k8s.ing.he-arc.ch
# (on met les 2 allowed host pour supporter les 2 versions NGINX mentionné plus tard)
```

# Serveur NGINX (serveur web)
```bash
nano /home/django/project/nginx.conf
```

Et ajouter ce qui est nécessaire (pour le projet, la version utilisée est celle du chapitre "[**Nouvelle configuration**](#nouvelle-configuration)")

## Ancienne configuration
> Il s'agit de l'ancienne configuration, elle a été sauvée dans `nginx.conf.old` (non présent de base)

```nginx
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

## Nouvelle configuration 
**(version actuelle)**

> Il s'agit de l'ancienne configuration, elle a été sauvée dans `nginx.conf.new` (non présent de base)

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

Il ne reste plus qu'à redémarrer le serveur NGINX :
```bash
sudo service nginx restart
```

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

`sudo systemctl restart gunicorn`
> Il peut être interessant de redémarrer le serveur Docker, pour s'assurer du bon fonctionnement du `custom-start.sh`

---->>>> Le serveur (partie back) est accessible
- https://vacances.k8s.ing.he-arc.ch/api/

# Configuration de la base de données
> Sur le servuer, on utilise une base de données Postgres

```bash
# Obtenir nos identifiants
sudo su

cat /root/config-mount/postgres-host ; echo
cat /root/config-mount/postgres-database ; echo
cat /root/config-mount/postgres-user ; echo
cat /root/config-mount/postgres-port ; echo
cat /root/secret-mount/postgres-password ; echo

exit # Quitter le mode root

# Les mettres dans le fichier ".env" du backend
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

## Création et population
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

# Ajouter le CSS de l'API Django
> pour les pages "`api` et `admin`"

```bash
cd /home/django/project/Vacances/api/
python manage.py collectstatic
```

# Finalisation

Pour s'assurer que tout marche correctement, redémarrer le serveur.

```bash
top | grep tail
# ou avec "top" et Chercher le PID de "tail"
sudo kill [PID]
```

et s'assurer que les pages sont accessibles :
- https://vacances.k8s.ing.he-arc.ch/
- https://vacances.k8s.ing.he-arc.ch/api/
- https://vacances.k8s.ing.he-arc.ch/api/admin

## Player "Admin"
Pour utiliser le compte "admin" créer, il faut lui ajouter un "Player" ayant le même nom que le "user" :
- `https://vacances.k8s.ing.he-arc.ch/api/admin/vacancesapp/player/add/`
- ![image](https://user-images.githubusercontent.com/80265286/234577656-f5bb867b-c04d-4150-87f9-bf7a669c3e19.png)


# Mettre à jour le site (MaJ manuelle)
    
```bash
cd /home/django/project/Vacances
git pull

# Si des changements ont été fait sur la base de données
cd /home/django/project/Vacances/api
python manage.py migrate
python manage.py loaddata pokemon_data.json # Seed

# Redémarrer les services
sudo systemctl restart gunicorn
sudo service nginx restart

# Et pour finir, mettre à jour les pages VueJS
cd /home/django/project/Vacances/frontend
npm run build
```

> ‼️ Si le backend est mis à jour, il arrive très souvent (pour ne pas dire toujours) que `GUnicorn` échoue lors du redémarrage.

Veuillez vérifier le [chapitre `Gunicorn qui ne redémarre pas`](#Gunicorn-qui-ne-redémarre-pas)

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

## Gunicorn qui ne redémarre pas

Lors de l'execution de la commande `sudo systemctl restart gunicorn`, le service peut redémarer, mais n'arrêter durant le redémarrage. Il faut alors le tuer manuellement et le redémarrer.

```bash
sudo systemctl restart gunicorn
# (attendre un peu, pour s'assurer du bon redémarrage du service)


# Vérifier que le service est bien en cours d'exécution
sudo systemctl status gunicorn
# Si le service est en cours d'execution, c'est bon
# Si le service n'est pas actif, suivre les instructions ci-dessous

# Obtention du PID de gunicorn
top | grep gunicorn
# Plusieurs peuvent apparaitre, il faut tous les tuer (le 1er ferme les autres)

sudo kill [PID]

# Redémarrer le service
sudo systemctl start gunicorn
```
