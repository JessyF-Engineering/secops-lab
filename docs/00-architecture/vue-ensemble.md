# Vue d’ensemble de l’infrastructure

## Objectif

Présenter le lab hébergé sur un serveur Scaleway : accès VPN, hyperviseur Proxmox, pare-feu pfSense et réseaux segmentés.

## Étapes

1. Installer Proxmox VE 9 sur Debian 13 (Scaleway).
2. Configurer WireGuard sur l’hôte (`wg0`, `10.10.10.1/24`) pour l’administration distante.
3. Conserver `vmbr0` pour l’accès externe, créer `vmbr1` (`10.0.0.1/24`) avec NAT pour le WAN pfSense (`10.0.0.2/24`).
4. Créer `vmbr2`, bridge interne VLAN-aware sans adresse IP sur l’hôte, et y raccorder le LAN pfSense (`vtnet1`).
5. Créer les VLAN MGMT/AD, SPLUNK, SOC, DMZ, IA et CICD dans pfSense.
6. Prévoir des VM dédiées aux services d’infrastructure et à la supervision.

```text
Internet → Scaleway / Proxmox (vmbr0)
                   ├─ wg0 : VPN 10.10.10.0/24
                   └─ vmbr1 : 10.0.0.1/24 (NAT)
                         └─ pfSense WAN : 10.0.0.2
                              └─ pfSense LAN / vmbr2 (trunk VLAN)
                                   ├─ VLAN 10 MGMT + AD
                                   ├─ VLAN 20 SPLUNK
                                   ├─ VLAN 30 SOC
                                   ├─ VLAN 40 DMZ
                                   ├─ VLAN 50 IA
                                   └─ VLAN 60 CICD
```

## Vérification

- VPN et interface Proxmox : vérifier l’accès via `https://10.10.10.1:8006`.
- `vmbr1` et NAT : sortie Internet validée avec le conteneur CT100 le 09/11.
- VLAN 10 : DHCP et ping de la passerelle validés le 23/11.
- VLAN 20 à 60 : interfaces créées le 24/11, tests de bout en bout encore à effectuer.
- Sortie Internet via pfSense : non confirmée dans le journal.

## Problèmes rencontrés et solutions

- L’ancien plan à 7 VLAN a été remplacé par 6 VLAN le 24/11 : mettre à jour tous les schémas.
- L’accès d’administration dépend de WireGuard : conserver une console de secours Scaleway avant toute modification réseau.
