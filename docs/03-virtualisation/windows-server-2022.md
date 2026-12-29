# Déploiement de Windows Server 2022

> État au 28/12/2026 : Serveur recensé dans la documentation existante ; AD documenté sommairement.

## Objectif

Préparer le serveur Windows destiné aux services d'identité.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

- Créer la VM Windows Server 2022 dans Proxmox et raccorder la carte au VLAN MGMT.
- Contrôler DHCP et la passerelle ; prévoir une IP fixe hors du pool DHCP pour un contrôleur de domaine.
- La documentation initiale recense la VM 102 ; le journal de décembre mentionne le contrôleur `dc01` du domaine `secops.lab`. La correspondance exacte de ces identifiants doit être vérifiée dans l'inventaire privé.
- Voir [AD DS](../04-active-directory/installation-adds.md).

## Vérification

La documentation initiale mentionne un bail DHCP et un ping de passerelle validés pour le serveur Windows. Le journal de décembre confirme la présence du domaine et de dc01, sans fournir les résultats détaillés de recette AD.

## Problèmes rencontrés et solutions

Un ping bloqué ne signifie pas que DHCP a échoué : contrôler le protocole autorisé et le pare-feu Windows.

## Compétences mobilisées

Virtualisation Windows Server, adressage, diagnostic ICMP.
