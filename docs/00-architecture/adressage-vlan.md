# Plan d’adressage IP et VLAN

## Objectif

Centraliser les sous-réseaux, passerelles, usages et adresses prévues sans publier l’IP publique du serveur.

## Étapes

| Réseau | Sous-réseau | Passerelle / adresse | Usage |
|---|---|---|---|
| VPN WireGuard | `10.10.10.0/24` | Hôte `10.10.10.1` | Accès distant |
| WAN pfSense / NAT | `10.0.0.0/24` | Proxmox `10.0.0.1`, pfSense `10.0.0.2` | Sortie réseau |
| LAN temporaire | `10.20.0.0/24` | pfSense `10.20.0.1` | Administration provisoire |
| VLAN 10 MGMT + AD | `10.20.10.0/24` | `10.20.10.1` | Administration, AD |
| VLAN 20 SPLUNK | `10.20.20.0/24` | `10.20.20.1` | Collecte et recherche |
| VLAN 30 SOC | `10.20.30.0/24` | `10.20.30.1` | Analyse sécurité |
| VLAN 40 DMZ | `10.20.40.0/24` | `10.20.40.1` | Services exposés (à sécuriser) |
| VLAN 50 IA | `10.20.50.0/24` | `10.20.50.1` | Agents IA |
| VLAN 60 CICD | `10.20.60.0/24` | `10.20.60.1` | Intégration continue |

- DHCP pfSense prévu/configuré : `.100` à `.200` par VLAN.
- `SRV-ENTREPRISE` (VM 102) : `10.20.10.100` obtenu par DHCP le 23/11 ; IP fixe `10.20.10.10` prévue pour AD.
- Machines prévues : Splunk `idx01 .11`, `sh01 .12`, `ds01 .13`, `hf01 .14` dans VLAN 20 ; `soc01 .10` VLAN 30 ; `web01 .10` VLAN 40 ; `ai01 .10` VLAN 50 ; `cicd01 .10` VLAN 60.
- **Attention :** la plage DHCP `.100–.200` ne doit pas contenir d’adresses réservées statiquement sans réservation cohérente.

## Vérification

- Dans pfSense, contrôler les interfaces et adresses `10.20.N.1/24`.
- Sur chaque VM : vérifier IP, masque, passerelle, DNS et VLAN Tag.
- Tester `ping 10.20.N.1`, puis `ping 1.1.1.1` et la résolution DNS.

## Problèmes rencontrés et solutions

- Le plan initial plaçait AD en VLAN 20 et prévoyait 7 VLAN. Le 24/11, AD a rejoint MGMT en VLAN 10 et les autres VLAN ont été renumérotés.
- Le 09/11, une incohérence entre les IP WireGuard `.2` et `.3` a été signalée : vérifier l’attribution actuelle avec `wg show`.
