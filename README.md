# TP 8 DevOps-: Lab d’introduction à Docker : création, exécution et gestion des conteneurs

Une image fournit les fichiers nécessaires à l’exécution. Chaque conteneur créé à partir de cette image possède sa propre couche de modifications. Un volume permet de conserver des fichiers après la suppression du conteneur.

## 1. Vérifier Docker et télécharger Nginx

Démarrer Docker Desktop ou Docker Engine, puis exécuter ces commandes depuis la racine du dépôt.

```bash
docker --version
docker info
docker search nginx
docker pull nginx:latest
docker images
```

## 2. Explorer les modes interactif et détaché

```bash
docker run -it --name test-ubuntu ubuntu:latest /bin/bash
# Dans Ubuntu, saisir exit pour revenir au terminal hôte.
docker ps -a
docker rm test-ubuntu
docker run -d --name mon-nginx -p 127.0.0.1:8080:80 nginx:latest
docker ps
docker port mon-nginx
docker stop mon-nginx
docker start mon-nginx
```

Le port [8080](http://localhost:8080) de la machine donne accès au port 80 du conteneur.

![Page par défaut de Nginx](captures/nginx.png)

## 3. Tester la persistance

```bash
docker volume create mon-volume
docker run -d --name nginx-perso -p 127.0.0.1:8081:80 -v mon-volume:/usr/share/nginx/html nginx:latest
docker cp index.html nginx-perso:/usr/share/nginx/html/
docker stop nginx-perso
docker rm nginx-perso
docker run -d --name nginx-perso -p 127.0.0.1:8081:80 -v mon-volume:/usr/share/nginx/html nginx:latest
```

## 4. Monter un dossier local et inspecter Nginx

```bash
docker run -d --name nginx-dev -p 127.0.0.1:8082:80 -v "${PWD}/site:/usr/share/nginx/html:ro" nginx:latest
docker run -d --name nginx-env -p 127.0.0.1:8083:80 -e NGINX_HOST=example.com -e NGINX_PORT=80 nginx:latest
docker inspect nginx-env
docker exec nginx-env nginx -t
docker logs nginx-env
docker exec -it nginx-env /bin/sh
```

## 5. Nettoyage

```bash
docker stop mon-nginx nginx-perso nginx-dev nginx-env
docker rm mon-nginx nginx-perso nginx-dev nginx-env
docker rmi nginx:latest
```
