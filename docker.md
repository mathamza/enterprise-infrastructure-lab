# Docker : apprentissage progressif

> **Statut : à confirmer par l'auteur.**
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
sudo docker inspect web-test
sudo docker stop web-test
sudo docker rm web-test
```

À comprendre ici : le mapping de port `hôte:conteneur`, la lecture des journaux, l'inspection des
métadonnées et le cycle de vie d'un conteneur. `docker ps -a` montre aussi les conteneurs arrêtés,
ce qui explique la plupart des conflits de nom.

## Étape 4 : construire sa propre image

Arborescence du projet :

```text
docker-nginx-lab/
├── Dockerfile
├── .dockerignore
├── html/
│   └── index.html
└── README.md
```

`Dockerfile` :

```dockerfile
FROM nginx:alpine
COPY html/ /usr/share/nginx/html/
EXPOSE 80
```

`.dockerignore` : au minimum `README.md`, `.git`, `*.log`. Une image ne doit embarquer que ce dont
le service a besoin.

Construction et exécution :

```bash
sudo docker build -t hamza-nginx-lab:1.0 .
sudo docker run -d --name hamza-web -p 8080:80 hamza-nginx-lab:1.0
curl -s http://127.0.0.1:8080 | head
sudo docker history hamza-nginx-lab:1.0
```

`docker history` sert à voir ce que l'image contient réellement, couche par couche.

## Étape 5 : volumes et persistance

Trois cas à distinguer, et à tester séparément :

- Données écrites dans la couche du conteneur : perdues à la suppression.
- Volume Docker : géré par Docker, survit au conteneur.
- Bind mount depuis l'hôte : le fichier de l'hôte est le fichier du conteneur.

Exercice : monter un répertoire de l'hôte en lecture seule sur `/usr/share/nginx/html`, modifier un
fichier côté hôte, recharger la page. Documenter les chemins et les permissions rencontrées, c'est
là que les erreurs arrivent.

```bash
sudo docker volume create lab-data
sudo docker volume ls
sudo docker volume inspect lab-data
```

## Étape 6 : réseaux Docker

```bash
sudo docker network create lab-network
sudo docker network ls
sudo docker run -d --name app1 --network lab-network nginx:alpine
sudo docker run --rm --network lab-network alpine ping -c 2 app1
```

Le point à retenir : sur un réseau Docker créé par l'utilisateur, les conteneurs se joignent par
leur nom. Sur le réseau `bridge` par défaut, cette résolution n'existe pas.

## Étape 7 : Docker Compose

`compose.yaml` :

```yaml
services:
  web:
    image: nginx:alpine
    container_name: compose-web
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    restart: unless-stopped
```

```bash
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs
sudo docker compose down
```

Compose décrit l'état voulu. `up -d` converge vers cet état, `down` le retire proprement. C'est le
même raisonnement qu'un playbook d'automatisation, à une autre échelle.

## Étape 8 : conteneuriser une application Java

Une fois les bases solides seulement. Pour WildFly, prendre une version maintenue et une image
officielle correspondant à cette version : les chemins, les variables et la commande de lancement
changent d'une génération à l'autre. Ne pas réutiliser un `Dockerfile` trouvé pour WildFly 11 en
espérant qu'il fonctionne sur une version récente, et inversement.

Points à documenter : port publié (un seul, celui du service), variables de configuration,
volume pour les déploiements, lecture des journaux, contrôle de santé.

## Tests de validation

- [ ] `docker --version` et `docker compose version` répondent, le service est actif au démarrage.
- [ ] `hello-world` s'exécute et se supprime sans laisser de conteneur.
- [ ] Nginx répond sur le port publié depuis un poste client, pas seulement depuis l'hôte.
- [ ] L'image personnelle se construit sans avertissement bloquant et sert le contenu attendu.
- [ ] Un volume survit à la suppression puis à la recréation du conteneur.
- [ ] Deux conteneurs du même réseau personnalisé communiquent par leur nom.
- [ ] `docker compose up -d` puis `down` laissent la machine dans l'état de départ.
- [ ] Aucun secret n'apparaît dans une image (`docker history`, inspection des couches).

## Dépannage

| Symptôme | Vérifications |
| --- | --- |
| `port is already allocated` | Processus ou conteneur déjà à l'écoute : `ss -ltnp`, `docker ps -a` |
| Le conteneur redémarre en boucle | `docker logs`, code de sortie, commande de démarrage, fichier de configuration monté |
| Page Nginx par défaut au lieu du contenu attendu | Chemin de destination du `COPY`, volume qui écrase le contenu de l'image |
| Permission refusée sur un bind mount | UID/GID du processus dans le conteneur, droits du répertoire hôte |
| `docker compose` inconnu | Version de Compose installée, plugin ou binaire autonome |
| Pas de résolution par nom entre conteneurs | Les deux conteneurs sont-ils sur le même réseau personnalisé |

## Sécurité

- Pas de `--privileged` sans raison écrite.
- Pas de port d'administration publié vers l'extérieur.
- Aucun secret dans un `Dockerfile` ni dans une image : les secrets se passent à l'exécution.
- Images officielles ou vérifiées, mises à jour et reconstruites régulièrement.
- Montages limités au strict nécessaire, si possible en lecture seule.
- `docker` sans `sudo` équivaut à un accès root : à traiter comme tel.

## Preuves à joindre

- Sortie de `docker --version` et `docker compose version`.
- `docker ps` avec les conteneurs de test.
- Capture de la page servie par Nginx.
- `Dockerfile`, `.dockerignore` et `compose.yaml` du dépôt.
- Journaux anonymisés et résultat des tests ci-dessus.
- Schéma simple des conteneurs, réseaux et volumes.

## À compléter

- Version de Docker Engine :
- Version de Docker Compose :
- Distribution et version de l'hôte :
- Images utilisées :
- Conteneurs créés :
- Ports publiés :
- Volumes et réseaux créés :
- Problèmes rencontrés et solutions :
- Date des tests :
