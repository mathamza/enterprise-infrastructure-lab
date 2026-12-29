# Sécurité des endpoints avec Trellix ePolicy Orchestrator


> **Statut : En cours.**
> Trellix ePO a été pratiqué en laboratoire (installation, console, déploiement d'agents,
> politiques). Ce document décrit la procédure et les tests de validation ; les versions exactes,
> le nombre d'endpoints et les captures sont dans la section `À compléter`.


## Objectif


Administrer de façon centralisée des postes de laboratoire depuis une console unique : déployer
l'agent, appliquer une politique, vérifier l'état de conformité et lire les événements remontés.


C'est la brique qui apprend à raisonner en parc, pas en machine isolée : une politique, un groupe,
des exceptions, un retour arrière.


## Avertissement


ePO est un produit sous licence. Ni les fichiers d'installation, ni les clés de licence, ni les
certificats privés ne doivent entrer dans ce dépôt. La documentation décrit la procédure, pas les
moyens d'obtenir le logiciel.


Aucun malware réel n'est manipulé dans ce laboratoire, y compris pour tester une détection. Les
tests utilisent des fichiers de test inoffensifs et documentés.


## Architecture


- VM `LAB-SEC`, Windows Server 2019, adresse fixe, nom d'hôte court et explicite.
- Base de données prise en charge par la version d'ePO installée (SQL Server), sur la même machine
  pour un laboratoire, sur un serveur distinct dès qu'on veut reproduire une architecture réelle.
- Console d'administration ePO, accessible depuis le réseau d'administration uniquement.
- Une ou plusieurs VM clientes de test (Windows) recevant l'agent.
- Réseau de laboratoire isolé, sans accès Internet nécessaire après l'installation des packages.


Vérifier la matrice de compatibilité de la version d'ePO retenue : système d'exploitation, version
et édition de SQL Server, navigateur pour la console. Une version d'ePO installée sur une base non
supportée fonctionne parfois, puis casse lors d'une mise à jour.


## Préparation


1. Vérifier la matrice de compatibilité ePO et noter les versions retenues.
2. Vérifier les prérequis Windows : rôle, composants, compte de service, droits.
3. Configurer l'adresse IP fixe, le nom d'hôte et la résolution DNS.
4. Dimensionner CPU, mémoire et disque selon la documentation, avec une marge pour la base.
5. Préparer le compte de service selon la documentation du produit, sans réutiliser un compte
   d'administration générale.
6. Relever les ports requis par la version installée (console, communication agent-serveur, dépôt).
