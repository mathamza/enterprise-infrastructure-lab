# Docker : apprentissage progressif


> **Statut : En cours.**
> Docker a été pratiqué en laboratoire : installation du moteur, exécution de conteneurs,
> construction d'une image, volumes, réseaux et Compose. Ce document décrit la progression suivie
> et les tests qui valident chaque étape. Les versions exactes, les dates et les captures sont
> listées dans la section `À compléter` : tant qu'elle est vide, l'étape n'est pas prouvée ici.


## Objectif


Savoir construire une image, lancer un conteneur, gérer la persistance des données et le réseau,
puis décrire une application multi-services avec Docker Compose, de façon reproductible.


## Périmètre


Docker s'apprend sur une VM Ubuntu Server dédiée, pas sur les serveurs Zimbra ou ePO. Ces produits
ont leurs propres exigences de stockage, de noyau et de licences ; les conteneuriser dès le début
mélange l'apprentissage de Docker et le dépannage du produit. On commence par Nginx et une petite
application de test.


## Étape 1 : installer Docker Engine


Utiliser la méthode officielle Docker pour la version d'Ubuntu installée, et une seule. Mélanger
le paquet `docker.io` de la distribution et le dépôt officiel Docker produit des conflits difficiles
à démêler.


```bash
docker --version
docker compose version
sudo systemctl status docker
```


Au début, `sudo docker ...` suffit. Ajouter un compte au groupe `docker` donne des privilèges
équivalents à root sur la machine : à décider en connaissance de cause, pas par confort.


## Étape 2 : premier conteneur


```bash
sudo docker run --rm hello-world
```


Ce que l'étape doit rendre clair : le téléchargement d'une image depuis un registre, la création
d'un conteneur à partir de cette image, l'exécution d'un processus isolé, puis sa suppression avec
`--rm`.


## Étape 3 : publier un service


```bash
sudo docker run -d --name web-test -p 8080:80 nginx:alpine
sudo docker ps
curl -I http://127.0.0.1:8080
sudo docker logs web-test
