# SRE Lab — Infrastructure de laboratoire

Laboratoire personnel réalisé dans le cadre du programme **SRE-90**.  
Ce dépôt documente la mise en place progressive d'une infrastructure Linux orientée administration système, réseau, supervision, fiabilité et pratiques SRE.

## Aperçu

### Architecture du lab

![Architecture du lab SRE semaine 1](images/lab-semaine-1-architecture.png)

### Environnement de travail

![Environnement du lab SRE semaine 1](images/lab-semaine-1.png)

## 1. Présentation

Ce projet constitue le laboratoire pratique du programme SRE-90. Il permet de construire progressivement une infrastructure Linux afin de travailler sur l'administration système, les réseaux, la supervision, la fiabilité et les pratiques SRE.

## 2. Environnement technique

| Composant | Configuration |
|---|---|
| Système hôte | Linux Mint 22.3 |
| Virtualisation | Incus 7.0.2 |
| Type d'instances | Conteneurs |
| Système invité | Ubuntu 24.04 LTS |
| Architecture | x86_64 |
| Projet Incus | `sre-project` |
| Pool de stockage | `default` (Btrfs) |

## 3. Architecture des serveurs

| Serveur | Adresse IP | CPU | RAM | Disque |
|---|---|---:|---:|---:|
| control-server | 10.200.90.130 | 2 | 2 Gio | 20 Gio |
| app-server | 10.200.90.212 | 1 | 1 Gio | 10 Gio |
| monitoring-server | 10.200.90.166 | 2 | 1 Gio | 20 Gio |

Les trois instances sont opérationnelles.

## 4. Architecture réseau

- Bridge : `incusbr-sre`
- Passerelle : `10.200.90.1/24`
- Réseau : `10.200.90.0/24`
- DHCP : activé
- NAT IPv4 : activé
- IPv6 : désactivé

Les trois serveurs communiquent entre eux et disposent d'un accès DNS et Internet.

## 5. Administration et accès

- Compte d'administration : `sre-admin`
- Accès SSH : port TCP 22
- Authentification SSH par mot de passe conservée pour l'accès au control-server.
- Accès SSH par clé configuré entre control-server et app-server.
- Utilisation de `sudo` pour les opérations administratives.

## 6. Sécurité

UFW est activé sur les trois serveurs :

- Refus des connexions entrantes par défaut.
- Autorisation des connexions sortantes.
- Refus du routage par défaut.
- Autorisation du port SSH 22 depuis `10.200.90.0/24`.
- Journalisation activée en mode low.

## 7. État d'avancement — Semaine 1

- [x] Création du projet Incus.
- [x] Configuration du réseau privé.
- [x] Création des trois serveurs Ubuntu.
- [x] Configuration des ressources CPU, RAM et stockage.
- [x] Configuration des accès SSH.
- [x] Vérification de la connectivité réseau.
- [x] Vérification DNS et accès Internet.
- [x] Vérification des ressources et services.
- [x] Configuration du pare-feu UFW.
- [x] Documentation initiale et publication GitHub.

## 8. Évolutions prévues

Le laboratoire sera enrichi progressivement conformément au programme SRE-90 :

- Fondamentaux Linux et réseau.
- Prometheus et Node Exporter.
- Grafana et alerting.
- Ansible (semaine 7).
- Centralisation des logs avec Loki.
- Gestion des incidents, SLO et sécurité.

## Objectif du dépôt

Ce dépôt sert de portfolio technique : il trace les étapes de construction du lab, les choix d'architecture et les compétences SRE mises en pratique au fil des semaines.
