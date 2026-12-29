# Supervision avec Zabbix 8


> **Statut : En cours.**
> Zabbix a été pratiqué en laboratoire (serveur, agents, hôtes, templates, alertes). Ce document
> décrit la procédure et les tests de validation ; les versions exactes, les hôtes réellement
> supervisés et les captures sont dans la section `À compléter`.


## Objectif


Superviser les machines et les services du laboratoire avec Zabbix : remonter les indicateurs
système, détecter une panne de service, envoyer une notification de test, et disposer d'un tableau
de bord lisible en un coup d'œil.


## Architecture


- Une VM dédiée `LAB-MON`, système compatible avec Zabbix 8, adresse fixe.
- Serveur Zabbix, base de données prise en charge par cette version, interface web.
- Agents Zabbix sur les machines Linux et Windows du laboratoire.
- Templates par type de système et par service.
- Un canal de notification de test, distinct de toute adresse personnelle.


Les versions de serveur, de base de données, d'interface et d'agent doivent être compatibles entre
elles. La matrice de compatibilité de la branche installée fait foi, pas un tutoriel plus ancien.


## Installation


1. Choisir le système d'exploitation et sa version, puis noter la décision.
2. Ajouter le dépôt officiel Zabbix correspondant à la branche 8, avec le paquet de dépôt adapté à
   la distribution.
3. Installer et initialiser la base de données (schéma et compte dédiés à Zabbix).
4. Installer le serveur, l'interface web et l'agent local.
5. Renseigner la connexion à la base dans la configuration du serveur et de l'interface.
6. Ouvrir les ports nécessaires : interface web, communication agent-serveur (10051), agent (10050).
7. Terminer l'assistant d'installation de l'interface, puis changer le mot de passe administrateur
   par défaut avant tout autre réglage.


Les noms de paquets et les chemins de fichiers varient d'une version à l'autre. Vérifier la
documentation de la branche installée avant de copier une commande.


## Ajouter les hôtes


Pour chaque machine du laboratoire, dans cet ordre :


1. Installer l'agent de la version compatible.
2. Autoriser l'adresse du serveur Zabbix dans la configuration de l'agent.
3. Vérifier la connectivité : `zabbix_get` depuis le serveur vers l'agent, port 10050.
4. Déclarer l'hôte dans l'interface avec son adresse et son groupe.
