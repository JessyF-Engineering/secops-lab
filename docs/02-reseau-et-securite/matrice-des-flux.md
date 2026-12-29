# Matrice des flux réseau

> État au 28/12/2026 : Flux documentés et contrôles cibles. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Identifier les échanges utiles sans reproduire les configurations de sécurité réelles.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

| Source logique | Destination logique | Protocole | Justification | État |
|---|---|---|---|---|
| Poste d'administration | Proxmox | WireGuard UDP | Accès VPN | Configuré |
| VPN | VLAN internes | ICMP | Diagnostic | Testé le 20/12 |
| VPN | Bastion MGMT | SSH TCP/22 | Administration | Testé |
| Bastion MGMT | Serveur web DMZ | SSH TCP/22 | ProxyJump | Testé |
| Poste via tunnel SSH | Nginx local | HTTP TCP/80 (dans le tunnel) | Consultation privée | Testé |
| Serveur web | Résolveur interne | DNS TCP/UDP 53 | Résolution de noms | Résolution constatée |
| Clients AD | Contrôleur de domaine | Flux AD/DNS nécessaires | Identités | À détailler |
| Sources de données | Collecteurs Splunk | Selon rôle/configuration | Collecte | À définir |
| Applications autorisées | SQL Server | Selon configuration | Accès données | À définir |

Un blog statique n'a pas besoin d'accéder à SQL Server. Les règles exactes, exceptions et adresses d'administration sont conservées hors de ce dépôt public.

## Vérification

Tester chaque flux prévu dans son contexte, noter source/destination, résultat et preuve anonymisée. Vérifier aussi les refus attendus.

## Problèmes rencontrés et solutions

Un filtrage doit tenir compte de l'état des connexions, du sens des flux et du pare-feu local.

## Compétences mobilisées

Matrice de flux, sécurité réseau, qualification.
