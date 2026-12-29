# Choix techniques et justification

> État au 28/12/2026 : Choix de conception documentés. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Expliquer les décisions d'architecture au-delà des procédures d'installation.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

| Décision | Justification | Contrepartie |
|---|---|---|
| Proxmox sur serveur dédié | Virtualisation KVM et LXC, contrôle réseau | Maintenance de l'hôte |
| WireGuard | Administration chiffrée, clés par appareil | Gestion des pairs et des routes |
| Bridge NAT privé | Sortie réseau des VM sans IP publique individuelle | Routage et NAT à maintenir |
| pfSense + trunk 802.1Q | Passerelles et politique de filtrage centralisées | Règles à qualifier par zone |
| Bastion SSH | Point de passage d'administration pour la DMZ | Dépendance au bastion et gestion des clés |
| Nginx statique | Blog léger, sans dépendance SQL pour sa consultation | Publication et mises à jour à automatiser |

La migration de WireGuard vers pfSense est une piste future, non une réalisation. Le choix actuel conserve le VPN sur Proxmox.

## Vérification

Relier les choix aux tests de [recette](../12-recette-technique/recette-infrastructure.md) et documenter les compromis avant mise en production.

## Problèmes rencontrés et solutions

Les conflits d'adressage et les difficultés de hotplug ont conduit à distinguer réseau VPN, transit et trunk interne.

## Compétences mobilisées

Conception, analyse de compromis, documentation technique.
