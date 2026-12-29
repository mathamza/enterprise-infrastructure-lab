# Serveur de messagerie Zimbra 8


> **Statut : En cours.**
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
