# Supervision avec Zabbix 8

> **Statut : à confirmer par l'auteur.**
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
5. Associer le template adapté (Linux par défaut, Windows par agent, service web pour le HTTP).
6. Contrôler les dernières données : un item non supporté est une erreur de configuration, pas un
   détail.

Hôtes du laboratoire : `LAB-MAIL` (Zimbra), `LAB-APP` (WildFly), `LAB-SEC` (Windows Server et ePO),
`LAB-DOCKER` (Docker).

## Indicateurs à suivre

- Disponibilité de l'hôte (agent joignable).
- Charge CPU et mémoire.
- Occupation des systèmes de fichiers.
- Trafic réseau par interface.
- État des services importants (SMTP, HTTP, base de données).
- Disponibilité HTTP de l'application de test, avec code de retour attendu.
- État des conteneurs Docker, via une méthode de collecte compatible avec la version installée.

## Triggers et notifications

Une alerte doit être utile : seuil et durée, pas une mesure instantanée. Quatre triggers suffisent
pour un laboratoire lisible :

| Trigger | Condition | Pourquoi |
| --- | --- | --- |
| Hôte inaccessible | Agent injoignable plus de 5 minutes | Panne machine ou réseau |
| Espace disque faible | Plus de 85 % utilisé sur `/` | Panne prévisible |
| CPU élevé | Charge supérieure à 90 % pendant 10 minutes | Saturation durable, pas un pic |
| Service web indisponible | Code HTTP différent de 200 sur deux contrôles consécutifs | Application arrêtée |

Les seuils sont des points de départ : les ajuster après quelques jours de données réelles, et
noter la valeur retenue.

Notification : configurer un média de test, déclencher une alerte contrôlée (arrêt volontaire du
service web, par exemple), vérifier la réception, puis remettre le service en route. Documenter le
délai observé entre la panne et la notification.

## Tableau de bord

Un tableau de bord par usage, pas un mur de graphes :

- Vue parc : disponibilité des quatre serveurs.
- Vue ressources : CPU, mémoire, disque sur les machines clés.
- Vue service : disponibilité HTTP de l'application de test et état des conteneurs.

## Tests de validation

- [ ] L'interface web répond et le compte administrateur n'est plus le mot de passe par défaut.
- [ ] Chaque hôte apparaît avec ses items supportés, sans item non supporté inexpliqué.
- [ ] Les dernières données arrivent pour chaque hôte (délai cohérent avec l'intervalle).
- [ ] L'arrêt d'un service déclenche le trigger attendu, dans le délai prévu.
- [ ] La notification de test est reçue.
- [ ] Le retour à la normale ferme l'alerte sans intervention manuelle.
- [ ] Le tableau de bord est lisible par quelqu'un qui n'a pas construit le laboratoire.

## Dépannage

| Symptôme | Vérifications |
| --- | --- |
| Agent injoignable | Service agent actif, `Server=` dans la configuration, pare-feu, port 10050 |
| Items non supportés | Template trop récent pour la version, chemin ou commande absente sur l'hôte |
| Interface en erreur après installation | Connexion à la base, schéma importé, version de PHP, droits sur les fichiers |
| Aucune notification | Média affecté à l'utilisateur, action et condition de l'action, test du média |
| Données absentes mais agent joignable | Intervalle de collecte, droits de l'utilisateur `zabbix`, journal du serveur |
| Alertes en rafale | Seuils trop bas, absence de durée, hôte ajouté deux fois |

## Sécurité

- Mot de passe administrateur changé immédiatement, comptes nominatifs ensuite.
- Interface web non exposée sur Internet, accessible depuis le réseau d'administration.
- Secrets de base de données hors du dépôt et hors des captures.
- Agent en écoute uniquement pour le serveur Zabbix (règle de pare-feu ou `Server=`).
- Supervision en lecture : l'agent ne doit pas donner de droits d'administration sur l'hôte.

## Preuves à joindre

- Tableau de bord anonymisé.
- Liste des hôtes et des templates associés.
- Graphe CPU, mémoire et disque sur un hôte.
- Alerte de test et notification reçue.
- Contrôle de disponibilité d'un service.
- Extrait de configuration de l'agent, sans secret.

## À compléter

- Version du serveur Zabbix :
- Système d'exploitation du serveur :
- Base de données et version :
- Agents installés (version et systèmes) :
- Hôtes supervisés :
- Triggers créés et seuils retenus :
- Canal de notification :
- Délai observé entre panne et alerte :
- Problèmes rencontrés et solutions :
- Date des tests :
