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
| Docker, apprentissage progressif | Docker Engine, Docker Compose | [docs/docker.md](docs/docker.md) | En cours |
| Supervision | Zabbix 8 | [docs/zabbix.md](docs/zabbix.md) | En cours |
| Serveur applicatif | WildFly 11 sur Ubuntu Server 22.04 | [docs/wildfly.md](docs/wildfly.md) | En cours |
| Serveur de messagerie | Zimbra 8 sur CentOS 7 | [docs/zimbra.md](docs/zimbra.md) | En cours |
| Sécurité des endpoints | Trellix ePolicy Orchestrator sur Windows Server 2019 | [docs/trellix-epo.md](docs/trellix-epo.md) | En cours |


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
