## Déploiement des channels

Suite à toutes les mésaventures que nous avons rencontrés lors du déploiement de notre application (notamment pour la partie des channels et des websockets), nous avons décidé de vous expliquer comment nous avons réussi à l'effectuer tout en rendant fonctionnel les chats.

Dans le cas où vous souhaiteriez plus de détails : 

https://channels.readthedocs.io/en/stable/deploying.html <br/>
ou encore <br/>
https://www.youtube.com/watch?v=21zhpMW6eqw <br/>
si ce dernier lien n'existe plus, prenez cette alternative <br/>
https://www.youtube.com/watch?v=dQw4w9WgXcQ <br/>

## Channels

Pour que les websockets fonctionnent sur HTTPS, il est nécessaire d'utiliser un autre service que uWSGI mis en place sur le serveur. Il est nécessaire d'utilser **daphne** ainsi que **redis**.

### Installations
```bash
sudo apt-get install daphne
sudo apt-get install redis
```  

### NGINX
Le fichier NGINX doit être modifié de la manière suivante: 

```txt
# Nginx configuration
# -------------------
# vim: set ft=nginx:
#

map $http_upgrade $connection_upgrade {
    default Upgrade;
    ''      close;
}

upstream uwsgi {
    server unix:/tmp/uwsgi.sock fail_timeout=0;
}

upstream daphne {
    server 127.0.0.1:8001 fail_timeout=0;
}


server {
    listen 80;
    server_name _;

    client_max_body_size 4G;

    root /var/www/app/public;

    access_log /var/www/logs/access.log;
    error_log /var/www/logs/error.log;

    index index.html index.htm;

    # WebSocket
    location /ws {
        ###proxy_pass http://127.0.0.1:8001;
        proxy_pass http://daphne;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        ###
        proxy_set_header X-Real-IP $remote_addr;
        ###
        proxy_redirect off;

        # WebSocket proxy.
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        # proxy_set_header Connection $http_connection;
        ###
        proxy_set_header Connection "upgrade";
    }

    location /static {
        autoindex on;
        alias /var/www/app/HE-Love/static_root;
    }

    location / {
        try_files $uri @wsgi;
    }

    location @wsgi {
        uwsgi_pass uwsgi;
        include uwsgi_params;
    }
}

```
### Services
Une fois que ces modifications ont été effectuées, il faut encore lancer redis et daphne sur le serveur.

**ATTENTION !! Ces commandes sont à exécuter en étant dans l'environnement virtuel ET dans le même dossier que le fichier "manage.py"**

```bash
screen -m -d -S daphne daphne -p 8001 He_Love.asgi:application
screen -m -d -S redis redis-server
```

