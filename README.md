# SecOps Lab — Infrastructure systèmes, réseau et sécurité

Lab d'infrastructure construit en binôme sur un serveur dédié Scaleway (Elastic Metal). Il reproduit progressivement les fonctions d'un système d'information : virtualisation, segmentation réseau, gestion des identités, administration sécurisée, services applicatifs, supervision et SOC.

**Auteurs : Fremor Jessy et Farhat Khalifa**

## Architecture

```mermaid
flowchart TB
    A["Poste d'administration"] -->|"VPN WireGuard"| P["Proxmox VE 9"]
    P --> N["vmbr1 · NAT"]
    N --> F["pfSense · routage et filtrage"]
    F --> T["vmbr2 · trunk 802.1Q"]
    T --> M["VLAN 10 · MGMT / AD"]
    T --> S["VLAN 20 · Splunk"]
    T --> C["VLAN 30 · SOC"]
    T --> W["VLAN 40 · DMZ"]
    T --> I["VLAN 50 · IA"]
    T --> D["VLAN 60 · CI/CD"]
    T --> B["VLAN 70 · DATA"]
    M --> J["Bastion SSH"]
    M --> AD["Active Directory / DNS"]
    W --> WEB["Ubuntu / Nginx · blog de test"]
    B --> SQL["SQL Server"]
    J -. "ProxyJump · SSH" .-> WEB
```

[Vue d'ensemble](docs/00-architecture/vue-ensemble.md) · [Plan d'adressage](docs/00-architecture/adressage-vlan.md) · [Choix techniques](docs/00-architecture/choix-techniques.md)

## Réalisations au 28 décembre 2026

| Domaine | État constaté dans le journal | Documentation |
|---|---|---|
| Virtualisation | Proxmox, conteneur Debian, VM Windows et Linux | [Fondations](docs/01-fondations/proxmox-scaleway.md), [VM Linux](docs/03-virtualisation/vm-linux.md) |
| Réseau | pfSense, trunk VLAN-aware, plan à sept VLAN, accès VPN vers les VLAN testé | [Segmentation](docs/02-reseau-et-securite/segmentation-vlan.md), [Routage](docs/02-reseau-et-securite/routage-inter-vlan.md) |
| Administration sécurisée | Bastion Ubuntu, clés SSH, ProxyJump et filtrage local ; tests consignés | [Bastion SSH](docs/02-reseau-et-securite/bastion-ssh.md) |
| Identités | AD `secops.lab`, contrôleur dc01 mentionné dans le journal ; procédure à compléter | [AD DS](docs/04-active-directory/installation-adds.md) |
| Base de données | Installation SQL Server rapportée le 07/12 ; recette à compléter | [SQL Server](docs/13-data/installation-sql-server.md) |
| DMZ | Nginx, aperçu du blog et durcissement applicatif ; consultation privée validée | [Serveur web](docs/07-dmz/serveur-web.md), [Sécurité](docs/07-dmz/securisation-services.md) |
| Splunk | Architecture cible et parcours Admin préparés ; déploiement non documenté | [Architecture Splunk](docs/05-splunk/architecture-splunk.md) |
| SOC, IA, CI/CD | Déploiements à documenter | [Plan du projet](#structure-du-dépôt) |

Le blog est consulté par tunnel SSH pendant sa phase de test. Il n'est pas publié sur Internet.

## Compétences techniques démontrées

- Administration Linux et Windows, virtualisation KVM/LXC avec Proxmox.
- VPN WireGuard, routage IPv4, NAT, VLAN 802.1Q, DHCP et filtrage pfSense.
- SSH par clé, bastion, ProxyJump, pare-feu local UFW et configuration réseau persistante.
- Déploiement d'un serveur web Nginx et contrôle de sa configuration.
- Diagnostic d'incidents réseau et systèmes, validation technique et documentation.

## Documentation

- [Installation Proxmox](docs/01-fondations/proxmox-scaleway.md) · [WireGuard](docs/01-fondations/wireguard-vpn.md) · [Bridges et NAT](docs/01-fondations/bridges-nat.md)
- [pfSense](docs/02-reseau-et-securite/installation-pfsense.md) · [Trunk 802.1Q](docs/02-reseau-et-securite/configuration-trunk-8021q.md) · [DHCP](docs/02-reseau-et-securite/configuration-dhcp.md) · [Matrice des flux](docs/02-reseau-et-securite/matrice-des-flux.md)
- [Bastion et accès SSH](docs/02-reseau-et-securite/bastion-ssh.md) · [Architecture DMZ](docs/07-dmz/architecture-dmz.md) · [Nginx](docs/07-dmz/serveur-web.md)
- [Gestion des incidents](docs/11-exploitation-et-maintenance/gestion-incidents.md) · [Recette technique](docs/12-recette-technique/recette-infrastructure.md)

## Structure du dépôt

```text
docs/
  00-architecture/
  01-fondations/
  02-reseau-et-securite/
  03-virtualisation/
  04-active-directory/
  05-splunk/
  06-soc/
  07-dmz/
  08-intelligence-artificielle/
  09-cicd/
  10-sauvegarde-et-restauration/
  11-exploitation-et-maintenance/
  12-recette-technique/
  13-data/
configs/   exemples assainis
schemas/   vue d'adressage
scripts/   automatisation
rapports/  livrables techniques
```

## Prochaines étapes

- Finaliser la qualification de la politique de sécurité avant toute ouverture externe.
- Compléter la documentation des identités et de SQL Server, puis déployer les composants Splunk.
- Automatiser les mises à jour du blog et prévoir un retour arrière ; préparer les sauvegardes et tests de restauration.

## Sécurité du dépôt

Les configurations publiées sont des exemples et la documentation n'inclut pas les secrets, les IP publiques, les identifiants nominatifs ou les exports réels. Les vérifications sensibles restent dans le journal privé. Les étapes non confirmées sont distinguées des réalisations.
