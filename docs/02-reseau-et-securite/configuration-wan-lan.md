# Configuration WAN et LAN de pfSense

> État au 28/12/2026 : Configuration mise en œuvre. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Distinguer le réseau de transit WAN du réseau interne VLAN-aware.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

1. Relier la première carte pfSense (`vtnet0`) à `vmbr1`, avec une IP statique et une passerelle vers Proxmox.
2. Relier la seconde (`vtnet1`) à `vmbr2` ; ce dernier ne porte pas d'IP sur l'hôte.
3. Assigner WAN et LAN depuis la console pfSense, puis configurer le LAN temporaire pour le poste d'administration.
4. Adapter le filtrage WAN au fait que le réseau de transit est privé et créer des autorisations strictement nécessaires, journalisées.
5. Configurer les interfaces VLAN sur `vtnet1`.

## Vérification

- Les deux interfaces ont été assignées le 17/11 ; accès web via VM Windows le 18/11.
- L'accès depuis le VPN vers les VLAN a été testé le 20/12.
- La qualification de la configuration de sécurité est à compléter avant exposition externe.

## Problèmes rencontrés et solutions

L'ajout de la carte LAN a échoué avant application du bridge ; `ifreload -a` puis `ip -br a` a permis de vérifier son existence. Le clavier console a imposé l'utilisation du pavé numérique puis de l'interface web.

## Compétences mobilisées

Réseaux WAN/LAN, interfaces virtuelles, filtrage, diagnostic.
