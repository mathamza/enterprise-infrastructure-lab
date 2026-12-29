# Serveur applicatif WildFly 11

> **Statut : à confirmer par l'auteur.**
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
5. Créer un compte système non privilégié et lui donner la propriété de l'installation.
6. Configurer l'écoute et les ports avant le premier démarrage en service.
7. Créer une unité systemd pour que le serveur démarre avec la machine.

Unité systemd de référence, à adapter aux chemins réels :

```ini
[Unit]
Description=WildFly Application Server
After=network.target

[Service]
Type=simple
User=wildfly
Group=wildfly
Environment=JBOSS_HOME=/opt/wildfly
ExecStart=/opt/wildfly/bin/standalone.sh -b 0.0.0.0 -bmanagement 192.168.100.30
ExecStop=/opt/wildfly/bin/jboss-cli.sh --connect --command=:shutdown
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wildfly
sudo systemctl status wildfly
```

`-b 0.0.0.0` expose le service ; `-bmanagement` limite la console à une interface précise. Ne pas
mettre `0.0.0.0` sur l'interface de management.

## Configuration et déploiement

- Mode `standalone` (le mode `domain` n'a d'intérêt qu'à partir de plusieurs serveurs).
- Créer un utilisateur d'administration avec `add-user.sh`, rôle Management, sans le réutiliser
  ailleurs.
- Déployer l'application : copie du `.war` dans `standalone/deployments/`, ou `deploy` depuis la CLI.
- Vérifier les journaux de démarrage et de déploiement dans `standalone/log/server.log`.
- Tester l'application depuis un poste client, pas seulement depuis la VM.

Ports usuels d'une configuration standard : `8080` (HTTP), `9990` (console de gestion). Ils se
changent dans `standalone.xml` ; vérifier la configuration effective avant d'écrire une règle de
pare-feu.

## Tests de validation

- [ ] WildFly démarre sans erreur, le service est `active (running)`.
- [ ] `http://192.168.100.30:8080` répond depuis un poste client autorisé.
- [ ] L'application WAR est déployée et affiche le résultat attendu.
- [ ] La console d'administration est joignable uniquement depuis le réseau d'administration.
- [ ] Un redémarrage de la VM remonte le service sans intervention.
- [ ] Les journaux ne contiennent pas d'erreur critique après le redémarrage.
- [ ] Un déploiement de remplacement se fait sans arrêt manuel du serveur.

## Dépannage

| Symptôme | Vérifications |
| --- | --- |
| Le serveur ne démarre pas | `JAVA_HOME`, version de Java, droits sur les répertoires, `server.log` |
| Déploiement refusé | Format du WAR, dépendances manquantes, message exact dans `server.log` |
| Accès distant impossible | Interface d'écoute (`-b`), pare-feu, réseau de la VM |
| Console inaccessible | `-bmanagement`, utilisateur créé par `add-user.sh`, port 9990 |
| Port déjà utilisé | `ss -ltnp`, autre instance WildFly, configuration des ports |
| Service arrêté au redémarrage | Unité systemd non activée, chemin de `ExecStart` erroné |

## Sécurité

- Service exécuté par un compte dédié, sans droits d'administration système.
- Console de gestion jamais exposée publiquement.
- Ports restreints par le pare-feu au réseau de laboratoire.
- Secrets de test uniquement, jamais commités.
- Étudier TLS et la gestion des certificats avant d'exposer un service, même en laboratoire.
- Prévoir la migration vers une version maintenue pour tout usage réel.

## Preuves à joindre

- `java -version` (sans information personnelle).
- État du service et extrait de `server.log` sans secret.
- Capture de l'application de test.
- Capture anonymisée de la console.
- Unité systemd utilisée.
- Schéma du déploiement.

## À compléter

- Version de Java :
- Version de WildFly :
- Mode utilisé :
- Nom de l'application WAR :
- Ports configurés :
- Service systemd configuré : Oui / Non
- Problèmes rencontrés et solutions :
- Date des tests :
