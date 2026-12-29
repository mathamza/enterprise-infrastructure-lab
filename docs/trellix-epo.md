# Sécurité des endpoints avec Trellix ePolicy Orchestrator

> **Statut : à confirmer par l'auteur.**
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
7. Faire un snapshot de la VM avant installation : c'est le retour arrière le plus rapide.

## Installation et configuration

1. Installer et configurer SQL Server : collation, authentification, compte dédié à ePO.
2. Lancer l'installateur ePO et renseigner la connexion à la base.
3. Terminer la configuration initiale de la console, puis changer le mot de passe administrateur.
4. Extraire et installer les extensions nécessaires (produits de sécurité des endpoints).
5. Construire le System Tree : groupes par rôle ou par système, pas un groupe unique.
6. Créer les politiques avant de déployer les agents, pour que le premier contact applique déjà
   l'état voulu.
7. Déployer l'agent sur une VM cliente, puis vérifier la communication et la conformité.

## Scénarios pratiques

### Scénario A : ajouter un endpoint

1. Préparer une VM cliente Windows de test, à jour, sans données personnelles.
2. Installer l'agent selon la méthode documentée (package, URL de déploiement ou tâche).
3. Vérifier que la machine apparaît dans le System Tree, dans le bon groupe.
4. Vérifier la date de dernière communication de l'agent.
5. Affecter une politique de test et forcer une mise à jour.
6. Confirmer côté client que la politique est appliquée, pas seulement envoyée.

### Scénario B : gérer une politique

- Créer une politique de test avec un réglage visible et sans risque.
- L'affecter à un groupe de test, en vérifier l'héritage.
- Comparer la configuration attendue avec celle réellement appliquée sur le poste.
- Documenter le retour arrière : détacher la politique, revenir à la politique héritée, forcer la
  mise à jour, vérifier le résultat.

### Scénario C : événements et dépannage

- Générer uniquement des événements de test non dangereux.
- Vérifier leur remontée dans la console, avec l'horodatage.
- Consulter les journaux de l'agent et l'état de sa communication.
- Noter le délai observé entre l'action sur le poste et l'événement dans la console.

## Tests de validation

- [ ] La console est accessible depuis le réseau d'administration, et seulement depuis lui.
- [ ] Le compte administrateur par défaut a été changé.
- [ ] L'agent est installé sur au moins une VM cliente et remonte sa dernière communication.
- [ ] Le System Tree contient les groupes prévus, avec les bons postes dedans.
- [ ] Une politique de test est appliquée et vérifiée côté client.
- [ ] Un événement de test remonte dans la console dans un délai documenté.
- [ ] La procédure de sauvegarde et de restauration de la base a été testée.
- [ ] Un retour arrière de politique a été effectué et vérifié.

## Dépannage

| Symptôme | Vérifications |
| --- | --- |
| Le poste n'apparaît pas dans le System Tree | Service agent, résolution du nom du serveur, port de communication, pare-feu |
| Agent installé mais aucune communication | Certificat ou clé d'agent, heure système, règle de pare-feu côté serveur |
| Politique envoyée mais non appliquée | Héritage, ordre des politiques, tâche de mise à jour, journal de l'agent |
| Console lente ou erreurs serveur | Ressources de la VM, croissance de la base, journaux ePO, espace disque |
| Installation bloquée | Version de SQL Server, collation, droits du compte de service, prérequis Windows |
| Événements absents | Filtres de la vue, période affichée, remontée de l'agent, espace de la base |

## Sécurité

- Accès à la console restreint, comptes nominatifs, droits minimaux.
- Mises à jour appliquées selon les versions prises en charge.
- Sauvegarde de la base et des éléments nécessaires à la restauration, testée.
- Aucune clé de licence, aucun certificat privé, aucun fichier d'installation dans le dépôt.
- Aucun test avec un échantillon malveillant réel.
- Les captures sont anonymisées : noms de machines, comptes et clés masqués.

## Preuves à joindre

- Schéma ePO, base de données et endpoints.
- Capture anonymisée du System Tree.
- Capture anonymisée d'une politique et de son héritage.
- État de communication d'un agent.
- Exemple d'événement de test anonymisé.
- Procédure de sauvegarde et de restauration, avec le résultat du test.

## À compléter

- Version d'ePO :
- Version et édition de SQL Server :
- Nom du serveur :
- Nombre d'endpoints de test :
- Méthode de déploiement de l'agent :
- Politiques testées :
- Délai observé entre action et événement :
- Problèmes rencontrés et solutions :
- Date des tests :
