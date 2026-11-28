# Lab d'infrastructure : Proxmox, WireGuard, pfSense et VLAN

Lab d'infrastructure construit sur un **serveur dédié Scaleway (Elastic Metal)**, pour apprendre et pratiquer la virtualisation, le réseau, la sécurité et, à terme, la supervision (Splunk) et le SOC.

**Auteurs** : Fremor Jessy et Farhat Khalifa

**Compétences travaillées** : VPN, Linux, virtualisation, réseau, pare-feu, segmentation par VLAN.

---

## Architecture

![Schéma d'architecture](schemas/architecture.svg)

```mermaid
flowchart TB
    PC["PC d'administration<br/>(client WireGuard)"] -- "Tunnel VPN<br/>10.10.10.0/24" --> HOTE
    subgraph HOTE["Serveur Scaleway : Proxmox VE 9 (bare metal)"]
        direction TB
        FW["Pare-feu Proxmox<br/>(SSH + VPN uniquement en entrée)"]
        VMBR1["vmbr1 : NAT<br/>10.0.0.0/24"]
        PF["pfSense (VM)<br/>WAN 10.0.0.2"]
        VMBR2["vmbr2 : bridge VLAN-aware"]
        FW --> VMBR1 --> PF --> VMBR2
        VMBR2 --> VLANS["VLAN 10 à 70<br/>10.20.N.0/24"]
    end
```

Principe : le serveur n'est joignable que par **SSH** et par le **tunnel WireGuard**. Les machines du lab sont dans un réseau privé, derrière **pfSense**, qui segmente et filtre les échanges entre les VLAN.

## Plan d'adressage

| Réseau | Plage | Rôle |
|---|---|---|
| VPN WireGuard | `10.10.10.0/24` | Accès d'administration (serveur `.1`, PC clients) |
| WAN de pfSense | `10.0.0.0/24` | Réseau NAT `vmbr1` (hôte `.1`, pfSense `.2`) |
| VLAN 10, MGMT | `10.20.10.0/24` | Administration |
| VLAN 20, AD | `10.20.20.0/24` | Active Directory |
| VLAN 30, Splunk | `10.20.30.0/24` | Splunk |
| VLAN 40, SOC | `10.20.40.0/24` | SOC |
| VLAN 50, DMZ | `10.20.50.0/24` | Services exposés |
| VLAN 60, IA | `10.20.60.0/24` | IA |
| VLAN 70, CI/CD | `10.20.70.0/24` | Intégration et déploiement continus |

pfSense porte l'adresse `.1` de chaque VLAN. Détail dans [docs/00-architecture/adressage-vlan.md](docs/00-architecture/adressage-vlan.md).

## Avancement

| Brique | VLAN | Statut |
|---|---|---|
| Proxmox VE sur Scaleway | – | Fait |
| VPN WireGuard | – | Fait |
| Pare-feu Proxmox | – | Fait |
| Réseau interne (bridges, NAT) | – | Fait |
| pfSense et VLAN | 10 | En cours |
| Active Directory | 20 | À venir |
| Splunk | 30 | À venir |
| SOC | 40 | À venir |
| DMZ | 50 | À venir |
| IA | 60 | À venir |
| CI/CD | 70 | À venir |
| Migration de WireGuard vers pfSense | – | À venir |

## Documentation

1. **Fondations** : [Proxmox sur Scaleway](docs/01-fondations/proxmox-scaleway.md), [VPN WireGuard](docs/01-fondations/wireguard-vpn.md), [Pare-feu Proxmox](docs/01-fondations/firewall-proxmox.md), [Bridges et NAT](docs/01-fondations/bridges-nat.md)
2. **pfSense** : [Installation](docs/02-reseau-et-securite/installation-pfsense.md), [VLAN et règles](docs/02-reseau-et-securite/segmentation-vlan.md)

Rapport complet : [Mise en place de l'infrastructure](rapports/mise-en-place-infrastructure.pdf)

## Choix de conception

- **Surface d'exposition minimale** : seuls SSH et le tunnel WireGuard sont ouverts sur l'IP publique du serveur.
- **Tout est derrière un pare-feu dédié** : pfSense filtre les échanges entre les réseaux, au lieu de laisser les machines se joindre librement.
- **Un VLAN par fonction** : un incident dans un réseau ne se propage pas aux autres.
- **Bridge VLAN-aware** : un seul bridge (`vmbr2`) transporte tous les VLAN, les étiquettes sont posées par pfSense et par les cartes des VM.

## Sécurité du dépôt

Ce dépôt ne contient **aucun secret** : pas de clés privées, de mots de passe, d'export de configuration pfSense ni d'adresse IP publique. Les fichiers de configuration sont fournis en `*.example`, avec des valeurs à remplacer (`<IP_PUBLIQUE>`, `<CLE_PRIVEE>`).

## Structure du dépôt

```
docs/        documentation par étape
schemas/     schéma d'architecture et adressage
configs/     exemples de configuration assainis
rapports/    rapport PDF
```

## Prochaines étapes

- Finir le VLAN 10 (administration) et ses règles de pare-feu
- Créer les VLAN 20 à 70 et leurs règles
- Déployer les machines de chaque VLAN
- Migrer le serveur WireGuard sur pfSense
