# Recette technique de l’infrastructure

> État au 28/12/2026 : Partiellement validée.

## Objectif

Rassembler les résultats et les contrôles restants avant une mise en service élargie.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

| Domaine | Résultat |
|---|---|
| Proxmox et VPN | Installation et accès d'administration documentés |
| NAT | Test CT100 validé |
| Trunk | `vlan_filtering 1` vérifié |
| Segmentation | Sept VLAN recensés ; recette de filtrage globale à compléter |
| Accès VPN → VLAN | Connectivité positive testée le 20/12 |
| Bastion | Accès fonctionnel et correction réseau documentés |
| Web Linux | SSH via bastion, refus sans clé, persistance après redémarrage |
| Nginx/blog | Consultation privée par tunnel validée |
| Active Directory | Domaine/dc01 recensés ; recette non détaillée |
| SQL Server | Installation rapportée ; recette non détaillée |
| Splunk / SOC / IA / CI/CD | Déploiement ou recette non documentés |
| Sauvegardes/restauration | À documenter |

Références : [connectivité](tests-connectivite.md), [DHCP](tests-dhcp.md), [isolation](tests-isolation-vlan.md).

## Vérification

Chaque opération doit être associée à un résultat observable et, si possible, une capture anonymisée. Une recette finale nécessite aussi des tests négatifs, de persistance et de restauration.

## Problèmes rencontrés et solutions

L'installation d'un service ne prouve pas sa disponibilité ni sa sécurité ; distinguer les états installé, testé et validé.

## Compétences mobilisées

Qualification technique, exploitation, traçabilité, sécurité.
