# Serveur applicatif WildFly 11


> **Statut : En cours.**
> WildFly a été pratiqué en laboratoire (installation, déploiement d'une application de test,
> administration). Ce document décrit la procédure et les tests de validation ; les versions
> exactes, le nom de l'application déployée et les captures sont dans la section `À compléter`.


## Objectif


Installer et administrer WildFly sur Ubuntu Server 22.04, déployer une application Java au format
WAR, et faire en sorte que le service démarre proprement après un redémarrage de la machine.


## Compatibilité, à lire avant d'installer


WildFly 11 est une version ancienne, certifiée sur Java 8. Ubuntu Server 22.04 ne fournit plus
OpenJDK 8 dans ses dépôts. Trois options, à trancher explicitement et à noter dans le dépôt :


1. Installer un JDK 8 depuis une source maintenue, pour rester fidèle à WildFly 11.
2. Utiliser une version de WildFly maintenue, compatible avec le JDK disponible.
3. Tester WildFly 11 sur un JDK plus récent, en sachant que ce n'est pas une combinaison supportée.


Ce laboratoire documente l'option retenue. Pour tout usage réel, la version maintenue est le bon
choix : WildFly 11 ne reçoit plus de correctifs de sécurité.


## Architecture


- VM `LAB-APP`, Ubuntu Server 22.04, adresse fixe.
- JDK compatible, installé avant WildFly.
- WildFly dans `/opt`, propriétaire : un compte système dédié, jamais `root`.
- Application de test au format `.war`.
- HTTP exposé au réseau de laboratoire, console d'administration limitée au réseau d'administration.


## Préparation et inventaire


```bash
hostnamectl
ip addr
java -version
df -h
free -h
```


À noter dans le dépôt : version d'Ubuntu, version de Java, version exacte de WildFly, compte système
qui exécute le service, chemins d'installation et de configuration.


## Installation


1. Mettre à jour le système.
2. Installer le JDK retenu et vérifier `java -version`.
3. Télécharger l'archive officielle WildFly depuis le site du projet, et vérifier son intégrité
   (somme de contrôle publiée par l'éditeur).
4. Extraire dans `/opt`, puis créer un lien symbolique stable vers le répertoire de version.
