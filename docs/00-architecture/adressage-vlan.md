# Plan d’adressage IP et VLAN

> État au 28/12/2026 : Plan révisé le 24/11 et complété le 05/12. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Centraliser les réseaux et leurs fonctions sans publier l'adressage public.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

| Réseau | Sous-réseau | Rôle |
|---|---|---|
| VPN WireGuard | `10.10.10.0/24` | Administration |
| Transit WAN/NAT pfSense | `10.0.0.0/24` | Liaison Proxmox-pfSense |
| LAN non tagué temporaire | `10.20.0.0/24` | Réseau d'administration initial |

| VLAN | Réseau | Passerelle | Fonction |
|---|---|---|---|
| 10 | `10.20.10.0/24` | `10.20.10.1` | MGMT / Active Directory / bastion |
| 20 | `10.20.20.0/24` | `10.20.20.1` | Splunk |
| 30 | `10.20.30.0/24` | `10.20.30.1` | SOC |
| 40 | `10.20.40.0/24` | `10.20.40.1` | DMZ / serveur web |
| 50 | `10.20.50.0/24` | `10.20.50.1` | IA |
| 60 | `10.20.60.0/24` | `10.20.60.1` | CI/CD |
| 70 | `10.20.70.0/24` | `10.20.70.1` | DATA / SQL Server |

Les passerelles VLAN sont portées par pfSense ; le plan DHCP initial réserve les plages `.100` à `.200`. Les IP fixes sont choisies hors pool DHCP ou réservées. Les services dc01, jumpbox, web01 et sql01 sont affectés à leurs zones respectives ; les adresses de gestion individuelles sont conservées dans l'inventaire privé. Les nœuds Splunk (indexer, search head, deployment server, heavy forwarder) sont prévus dans le VLAN 20.

## Vérification

- Contrôler les interfaces pfSense, les baux et l'absence de doublons.
- Connectivité VPN vers les VLAN testée le 20/12 ; l'attribution DHCP doit être qualifiée individuellement sur chaque segment.
- Le VLAN DATA a été ajouté le 05/12 ; l'installation de SQL Server est rapportée le 07/12.

## Problèmes rencontrés et solutions

Le plan initial séparait AD ; le plan du 24/11 l'intègre dans MGMT et modifie les affectations. Le VLAN 70 est réintroduit pour DATA en décembre, et non pour CI/CD. Ne pas confondre les anciennes versions du plan.

## Compétences mobilisées

Adressage IPv4, VLAN, passerelles, DHCP, inventaire réseau.
