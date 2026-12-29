# Segmentation réseau par VLAN

> État au 28/12/2026 : Plan à sept VLAN ; qualification du filtrage à poursuivre. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Séparer les fonctions du SI et établir les frontières où pfSense contrôle les flux.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

1. Activer le mode VLAN-aware sur `vmbr2` et créer les interfaces VLAN sur le parent LAN de pfSense.
2. Assigner à chaque VLAN sa passerelle statique, activer les interfaces et définir les plages DHCP nécessaires.
3. Associer les cartes VM aux tags correspondants.
4. Définir les autorisations nécessaires entre zones et conserver une politique de moindre privilège comme cible de qualification.

| VLAN | Réseau | Passerelle | Fonction |
|---|---|---|---|
| 10 | `10.20.10.0/24` | `10.20.10.1` | MGMT / Active Directory / bastion |
| 20 | `10.20.20.0/24` | `10.20.20.1` | Splunk |
| 30 | `10.20.30.0/24` | `10.20.30.1` | SOC |
| 40 | `10.20.40.0/24` | `10.20.40.1` | DMZ / serveur web |
| 50 | `10.20.50.0/24` | `10.20.50.1` | IA |
| 60 | `10.20.60.0/24` | `10.20.60.1` | CI/CD |
| 70 | `10.20.70.0/24` | `10.20.70.1` | DATA / SQL Server |

Le VLAN DATA a été ajouté le 05/12. Pour les règles, consulter la [politique de filtrage](politique-de-filtrage.md).

## Vérification

- VLAN 10 : DHCP et passerelle validés selon la documentation existante.
- Accès depuis le VPN vers les VLAN testé le 20/12 ; le journal ne détaille pas chaque destination.
- Isolation : effectuer des tests positifs et négatifs par flux ; ne pas assimiler segmentation et isolation validée.

## Problèmes rencontrés et solutions

Le tag Proxmox a initialement provoqué une erreur de hotplug ; activer VLAN-aware. Une interface nouvellement créée nécessite d'être activée avec une adresse statique pour configurer DHCP.

## Compétences mobilisées

VLAN, adressage, filtrage inter-réseaux, validation.
