# Tableau d’adressage synthétique

> État au 28/12/2026 : Sept VLAN recensés. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Offrir une vue synthétique des zones réseau et de leurs passerelles.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

| VLAN | Réseau | Passerelle | Fonction |
|---|---|---|---|
| 10 | `10.20.10.0/24` | `10.20.10.1` | MGMT / Active Directory / bastion |
| 20 | `10.20.20.0/24` | `10.20.20.1` | Splunk |
| 30 | `10.20.30.0/24` | `10.20.30.1` | SOC |
| 40 | `10.20.40.0/24` | `10.20.40.1` | DMZ / serveur web |
| 50 | `10.20.50.0/24` | `10.20.50.1` | IA |
| 60 | `10.20.60.0/24` | `10.20.60.1` | CI/CD |
| 70 | `10.20.70.0/24` | `10.20.70.1` | DATA / SQL Server |

[Plan détaillé](../docs/00-architecture/adressage-vlan.md).

## Vérification

Comparer les interfaces et la configuration réellement appliquée au plan ; contrôler la connectivité et le DHCP selon le VLAN.

## Problèmes rencontrés et solutions

Le plan du 24/11 a regroupé MGMT et AD ; le réseau DATA a été ajouté le 05/12.

## Compétences mobilisées

Adressage, gestion du référentiel réseau.
