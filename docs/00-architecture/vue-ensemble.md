# Vue d’ensemble de l’infrastructure

> État au 28/12/2026 : Architecture déployée par étapes. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Présenter l'architecture et les chemins logiques des flux.

## Prérequis

[Plan d'adressage](adressage-vlan.md).

## Étapes

```mermaid
flowchart TB
 A[Poste administration] -->|WireGuard| P[Proxmox VE 9]
 P --> NAT[vmbr1 NAT]
 NAT --> PF[pfSense]
 PF --> TR[vmbr2 trunk VLAN-aware]
 TR --> M[VLAN 10 MGMT / AD]
 TR --> S[VLAN 20 SPLUNK]
 TR --> C[VLAN 30 SOC]
 TR --> W[VLAN 40 DMZ]
 TR --> I[VLAN 50 IA]
 TR --> CI[VLAN 60 CICD]
 TR --> DATA[VLAN 70 DATA]
 M --> J[Bastion SSH]
 M --> AD[DC / DNS]
 W --> WEB[Ubuntu Nginx]
 DATA --> SQL[SQL Server]
 J -. SSH ProxyJump .-> WEB
```

- L'hôte porte le VPN, le bridge public et le transit NAT.
- pfSense assure le routage des réseaux VLAN ; le bridge LAN transporte les tags, sans adresse IP d'administration de l'hôte.
- L'administration du serveur web passe par un bastion installé dans MGMT.
- Splunk, SOC, IA et CI/CD restent des briques dont le déploiement est à documenter.

## Vérification

- Sortie Internet depuis le conteneur de test validée le 09/11.
- Trunk VLAN-aware contrôlé le 18/11.
- Accès du poste VPN vers les VLAN validé le 20/12.
- SSH via bastion et accès privé à Nginx validés le 27–28/12.
- La recette de sécurité globale reste à compléter.

## Problèmes rencontrés et solutions

Les premières affectations VLAN ont été révisées pour éviter un conflit avec le VPN et regrouper AD/MGMT. Le routage explicite vers pfSense a ensuite permis l'administration depuis le poste VPN.

## Compétences mobilisées

Conception, virtualisation, segmentation réseau, architecture d'accès sécurisé.
