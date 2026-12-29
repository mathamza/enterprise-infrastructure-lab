# Serveur de messagerie Zimbra 8

> **Statut : à confirmer par l'auteur.**
> Zimbra a été pratiqué en laboratoire (installation, comptes, webmail, services). Ce document
> décrit la procédure et les tests de validation ; les versions exactes, le domaine retenu et les
> captures sont dans la section `À compléter`.

## Objectif

Déployer un serveur de messagerie Zimbra de laboratoire, puis comprendre les dépendances réelles
d'un service mail : nom d'hôte, DNS, enregistrements MX, services internes et accès webmail. C'est
un exercice sur les prérequis, pas seulement sur l'installateur.

## Avertissement

CentOS 7 et Zimbra 8 sont en fin de vie. Cette combinaison n'a sa place que dans un réseau de
laboratoire isolé, jamais sur un serveur exposé à Internet. Pour une messagerie réelle, partir sur
une version Zimbra maintenue et un système supporté.

## Architecture

- VM `LAB-MAIL`, CentOS 7, adresse fixe.
- Nom d'hôte FQDN, par exemple `mail.lab.example`, identique partout : `hostname`, `/etc/hosts`, DNS.
- Zone DNS de laboratoire avec enregistrement A vers le serveur et enregistrement MX pointant vers
  ce même nom.
- Webmail accessible depuis un poste du réseau de laboratoire, administration limitée.
- Certificat TLS de laboratoire, auto-signé, avec la chaîne et le nom corrects.

`lab.example` est un domaine de laboratoire réservé. Ne jamais utiliser un domaine réel qui
appartient à quelqu'un d'autre.

## Préparation

1. Créer la VM et installer CentOS 7 avec les ressources adaptées (mémoire, disque, swap).
2. Configurer l'adresse IP fixe et la passerelle.
3. Définir le nom d'hôte FQDN avant toute installation.
4. Configurer la résolution directe et, si l'environnement l'exige, inverse.
5. Vérifier la date, l'heure et la synchronisation NTP.
6. Désactiver ou adapter ce qui bloque l'installateur : SELinux en mode permissif pour la durée du
   laboratoire, pare-feu ouvert uniquement sur les ports nécessaires.
7. Vérifier les prérequis exacts de la version Zimbra utilisée.

Commandes de diagnostic à passer avant l'installateur, et à noter dans le dépôt :

```bash
hostnamectl
hostname -f
ip addr
ip route
cat /etc/resolv.conf
getent hosts mail.lab.example
dig MX lab.example +short
timedatectl
```

Un `hostname -f` qui renvoie autre chose que le FQDN attendu fait échouer l'installation, ou la fait
réussir de travers. C'est la première cause d'échec sur ce type de montage.

## Installation et configuration

1. Télécharger l'archive d'installation correspondant à la version retenue, depuis la source
   officielle, et vérifier son intégrité.
2. Extraire, puis lancer `./install.sh` depuis le répertoire extrait.
3. Choisir le domaine mail, le mot de passe administrateur, et les composants installés.
4. Laisser l'installateur configurer les services, puis vérifier leur état.
5. Créer au moins deux comptes de test.
6. Configurer le certificat TLS de laboratoire et redémarrer les services concernés.

```bash
su - zimbra
zmcontrol status
zmprov ca user1@lab.example 'MotDePasseDeLabo'
zmprov ca user2@lab.example 'MotDePasseDeLabo'
zmprov gaa
```

Ne pas copier aveuglément une commande tirée d'un tutoriel d'une autre version : les prérequis, les
chemins et les options changent.

## Tests de validation

- [ ] `zmcontrol status` affiche tous les services en cours d'exécution.
- [ ] Le webmail s'ouvre depuis un poste client du réseau de laboratoire.
- [ ] Deux comptes de test s'échangent un message dans les deux sens.
- [ ] Un client de messagerie externe au serveur récupère le message (IMAP ou POP).
- [ ] Les enregistrements A et MX se résolvent correctement depuis un poste client.
- [ ] Le certificat présenté correspond au nom utilisé dans le navigateur.
- [ ] Les journaux ne contiennent pas d'erreur de résolution ou d'authentification en boucle.
- [ ] Un redémarrage de la VM remonte les services sans intervention.

## Dépannage

| Symptôme | Vérifications |
| --- | --- |
| Le webmail ne s'ouvre pas | IP, DNS, services, pare-feu, port d'accès, certificat refusé par le navigateur |
| Les messages ne sont pas distribués | MX, résolution du domaine, services SMTP, journaux de `postfix` |
| Le nom du serveur ne se résout pas | `hostname -f`, `/etc/hosts`, zone DNS, cache du client |
| Un service ne démarre pas | `zmcontrol status`, journaux dans `/opt/zimbra/log`, espace disque, dépendances |
| Problème TLS | Nom du certificat, chaîne, date système, magasin de confiance du client |
| Installateur bloqué sur un prérequis | FQDN, mémoire, swap, SELinux, paquets manquants |

## Sécurité et bonnes pratiques

- Mots de passe de laboratoire robustes, jamais réutilisés ailleurs.
- Aucun mot de passe, clé privée, jeton ou sauvegarde contenant des données réelles dans le dépôt.
- Accès à l'administration limité au réseau d'administration.
- Ports ouverts notés et justifiés un par un.
- Sauvegarde avant tout changement important, et test de restauration documenté.
- Aucun vrai compte ni message confidentiel dans les captures : comptes de test uniquement.

## Preuves à joindre

- Schéma réseau sans information sensible.
- Écran de connexion au webmail avec des données fictives.
- Sortie de `zmcontrol status`.
- Enregistrements DNS et MX anonymisés.
- Résultat du test d'envoi et de réception.
- Tableau des problèmes rencontrés et des solutions.

## À compléter

- Version exacte de Zimbra :
- Version exacte de CentOS :
- FQDN :
- Adresse IP :
- Type de DNS utilisé :
- Méthode de sauvegarde testée :
- Problèmes rencontrés et solutions :
- Date des tests :
