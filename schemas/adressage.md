# Tableau d’adressage

## Objectif

Donner une vue synthétique des réseaux et des machines du lab.

## Étapes

| VLAN / réseau | Sous-réseau | Passerelle | État |
|---|---|---|---|
| WireGuard | `10.10.10.0/24` | `10.10.10.1` | VPN installé ; IP pairs à revérifier |
| WAN pfSense | `10.0.0.0/24` | `10.0.0.1` | NAT CT100 validé |
| LAN temporaire | `10.20.0.0/24` | `10.20.0.1` | À retirer après validation MGMT |
| 10 MGMT + AD | `10.20.10.0/24` | `10.20.10.1` | DHCP + ping validés |
| 20 SPLUNK | `10.20.20.0/24` | `10.20.20.1` | Configuré, test VM à faire |
| 30 SOC | `10.20.30.0/24` | `10.20.30.1` | Configuré, test VM à faire |
| 40 DMZ | `10.20.40.0/24` | `10.20.40.1` | Configuré, test VM à faire |
| 50 IA | `10.20.50.0/24` | `10.20.50.1` | Configuré, test VM à faire |
| 60 CICD | `10.20.60.0/24` | `10.20.60.1` | Configuré, test VM à faire |

Les adresses des machines prévues figurent dans `docs/00-architecture/adressage-vlan.md`.

## Vérification

- Comparer ce tableau à `Interfaces → Assignments` et `Services → DHCP Server` dans pfSense.
- Contrôler chaque VM avec `ipconfig /all` ou `ip -br a`.
- Vérifier l’absence de conflits entre IP fixes et plage DHCP.

## Problèmes rencontrés et solutions

- Plan initial de 7 VLAN obsolète → remplacer par les 6 VLAN définis le 24/11.
- Adresses WireGuard client `.2`/`.3` à confirmer.
- Aucun test de bout en bout consigné pour les VLAN 20 à 60.
