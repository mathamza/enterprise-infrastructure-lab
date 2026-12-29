# Enterprise Infrastructure Lab

Laboratoire d'infrastructure d'entreprise, documenté brique par brique : messagerie, serveur
applicatif, sécurité des postes, supervision, conteneurs, puis intégration des services entre eux.

C'est de la documentation d'ingénierie, pas une vitrine. Chaque projet porte un statut explicite,
chaque document sépare la procédure des tests de validation, et les sections `À compléter` signalent
un manque réel, pas un oubli de mise en forme.

## Statut des projets

Légende :

| Statut | Sens |
| --- | --- |
| **Réalisé** | Installation et tests de validation menés jusqu'au bout, preuves jointes |
| **En cours** | Installation commencée, tests ou preuves encore incomplets |
| **Planifié** | Procédure écrite, pas encore exécutée |
| **À confirmer par l'auteur** | Technologie pratiquée en laboratoire, niveau d'avancement pas encore documenté ici |

| Projet | Technologie | Document | Statut |
| --- | --- | --- | --- |
| Docker, apprentissage progressif | Docker Engine, Docker Compose | [docs/docker.md](docs/docker.md) | À confirmer par l'auteur |
| Supervision | Zabbix 8 | [docs/zabbix.md](docs/zabbix.md) | À confirmer par l'auteur |
| Serveur applicatif | WildFly 11 sur Ubuntu Server 22.04 | [docs/wildfly.md](docs/wildfly.md) | À confirmer par l'auteur |
| Serveur de messagerie | Zimbra 8 sur CentOS 7 | [docs/zimbra.md](docs/zimbra.md) | À confirmer par l'auteur |
| Sécurité des endpoints | Trellix ePolicy Orchestrator sur Windows Server 2019 | [docs/trellix-epo.md](docs/trellix-epo.md) | À confirmer par l'auteur |

Chaque document s'ouvre sur un encadré de statut. Tant que la section `À compléter` n'est pas
remplie (versions exactes, dates des tests, captures anonymisées), le projet n'est pas présenté
comme validé.

## Architecture du laboratoire

Réseau isolé, une machine par brique, un poste d'administration pour accéder aux consoles. Les
adresses sont un plan de travail : à adapter à votre hyperviseur et à vérifier avant de démarrer.

```mermaid
flowchart TB
  admin["Poste d'administration<br/>192.168.100.1"]
  subgraph LAB["Réseau de laboratoire isolé 192.168.100.0/24"]
    mail["LAB-MAIL<br/>CentOS 7 · Zimbra 8<br/>192.168.100.10"]
    mon["LAB-MON<br/>Zabbix 8<br/>192.168.100.20"]
    app["LAB-APP<br/>Ubuntu 22.04 · WildFly 11<br/>192.168.100.30"]
    sec["LAB-SEC<br/>Windows Server 2019 · Trellix ePO<br/>192.168.100.40"]
    docker["LAB-DOCKER<br/>Ubuntu 22.04 · Docker<br/>192.168.100.50"]
  end
  admin --> LAB
  mon -. "supervision" .-> mail
  mon -. "supervision" .-> app
  mon -. "supervision" .-> sec
  mon -. "supervision" .-> docker
  sec -. "agents ePO" .-> app
```

### Plan d'adressage

| Machine | Système | Adresse | Rôle |
| --- | --- | --- | --- |
| LAB-MAIL | CentOS 7 | 192.168.100.10 | Zimbra 8, webmail, SMTP |
| LAB-MON | Linux compatible Zabbix 8 | 192.168.100.20 | Serveur et interface Zabbix |
| LAB-APP | Ubuntu Server 22.04 | 192.168.100.30 | WildFly 11, application de test |
| LAB-SEC | Windows Server 2019 | 192.168.100.40 | Trellix ePO, base de données |
| LAB-DOCKER | Ubuntu Server 22.04 | 192.168.100.50 | Docker Engine, Compose |

Règles à respecter et à documenter :

- Mode réseau isolé ou host-only pour les premiers tests, jamais d'exposition directe sur Internet.
- Une adresse IP fixe par serveur, un nom d'hôte et une résolution DNS cohérents.
- Vérification de la connectivité avec `ping`, puis des ports réellement nécessaires.
- Consoles d'administration joignables uniquement depuis le réseau d'administration.
- Règles de pare-feu notées au fur et à mesure, avec les ports effectivement ouverts.

## Technologies

| Domaine | Outils |
| --- | --- |
| Virtualisation | VMware ESXi 7 |
| Messagerie | Zimbra Collaboration 8 sur CentOS 7 |
| Applicatif | WildFly 11 sur Ubuntu Server 22.04 |
| Sécurité des endpoints | Trellix ePolicy Orchestrator sur Windows Server 2019 |
| Supervision | Zabbix 8 |
| Conteneurs | Docker Engine, Docker Compose |

CentOS 7, Zimbra 8 et WildFly 11 ne sont plus les versions recommandées aujourd'hui. Elles sont
utilisées ici comme support d'apprentissage, dans un réseau fermé, avec la conscience des limites :
chaque document le rappelle et indique la version à privilégier pour un usage réel.

## Objectifs du laboratoire

- Déployer et administrer des serveurs virtuels, du disque à l'accès client.
- Configurer les services réseau de base : adressage, nommage, résolution, routage.
- Superviser la disponibilité et les performances d'un parc de machines.
- Administrer la sécurité d'un parc de postes depuis une console centrale.
- Construire, exécuter et décrire des applications conteneurisées.
- Documenter une procédure d'installation, un test de validation et un dépannage de bout en bout.

## Scénarios d'intégration

Statut : **Planifié**. Ils relient les cinq briques et se traitent une fois les projets individuels
documentés.

| Scénario | Contenu | Ce que ça prouve |
| --- | --- | --- |
| Supervision du parc | Ajout des quatre serveurs à Zabbix, templates, triggers, tableau de bord | Le parc est observable et les alertes sont utiles |
| Service applicatif supervisé | Application de test sur WildFly, disponibilité HTTP contrôlée par Zabbix | Une panne applicative déclenche une alerte, pas une découverte tardive |
| Endpoint géré | VM cliente rattachée à ePO, politique de laboratoire appliquée, événements remontés | La gestion centralisée des postes fonctionne |
| Notifications | Canal de test Zabbix, alerte contrôlée, réception vérifiée | L'alerte arrive vraiment à un humain |
| Site conteneurisé | Nginx dans Docker, supervision de la VM et du site | Le cycle de vie d'un conteneur est compris et surveillé |

## Comment lire ce dépôt

1. Lisez le statut en tête du document : il indique où en est réellement le projet.
2. La procédure donne les étapes dans l'ordre, avec les commandes et les vérifications.
3. La section `Tests de validation` liste ce qui doit être vrai à la fin. Sans ces tests, le projet
   n'est pas terminé.
4. La section `Dépannage` reprend les symptômes rencontrés et leur cause.
5. La section `À compléter` liste ce qui manque encore dans ce dépôt.

## Méthode de travail

Chaque brique suit le même cycle : planifier (objectif, architecture, prérequis), préparer (VM,
réseau, adressage, ressources), installer (documentation de la version choisie), configurer
(comptes, services, ports), tester (prouver que le service fonctionne), dépanner (symptôme, cause,
solution), documenter (commandes, captures, schémas, versions), publier après vérification qu'aucune
information sensible ne part dans le dépôt.

## Sécurité et avertissement

- Ce dépôt ne contient aucun mot de passe, clé privée, certificat, jeton, fichier de licence ni
  donnée personnelle. Les captures sont anonymisées avant publication.
- Aucun installateur propriétaire ni binaire sous licence n'est redistribué ici.
- Aucun test de malware réel n'a sa place dans ce laboratoire, y compris sur ePO.
- Les adresses, domaines et comptes cités sont des valeurs de laboratoire. `lab.example` n'appartient
  à personne et ne doit pas être remplacé par un domaine réel.
- Les versions anciennes utilisées ici conviennent à un laboratoire isolé, pas à une mise en
  production.

## Licence

MIT, voir [LICENSE](LICENSE). Les extraits de configuration et les scripts sont réutilisables ; les
captures et les schémas restent la propriété de leur auteur.
