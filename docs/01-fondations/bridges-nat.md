# Bridges réseau et NAT Proxmox

## Objectif

Créer un réseau privé pour les VM et permettre leur sortie Internet sans leur attribuer d’IP publique.

## Étapes

1. Sauvegarder `/etc/network/interfaces` avant modification.
2. Conserver `vmbr0` relié à la carte physique pour le réseau public.
3. Créer `vmbr1` en `10.0.0.1/24`, `bridge-ports none`.
4. Activer `net.ipv4.ip_forward=1`.
5. Configurer une règle `MASQUERADE` pour `10.0.0.0/24` vers `vmbr0`.
6. Créer CT100 (`10.0.0.10/24`, passerelle `10.0.0.1`) pour valider la sortie Internet.
7. Créer `vmbr2` sans IP pour le LAN pfSense et le rendre VLAN-aware (`bridge-vlan-aware yes`, `bridge-vids 2-4094`).
8. Raccorder le WAN pfSense à `vmbr1` et son LAN à `vmbr2`.
9. Le 19/12, le forwarding a été rendu persistant et une route vers les VLAN a été ajoutée via pfSense. Voir [routage VPN](../02-reseau-et-securite/routage-inter-vlan.md).

## Vérification

```bash
ip -br a
sysctl net.ipv4.ip_forward
iptables -t nat -S POSTROUTING
pct config 100
ip -d link show vmbr2 | grep vlan_filtering
```

Le traceroute CT100 vers `1.1.1.1` a confirmé la sortie Internet le 09/11. Le bridge `vmbr2` a affiché `vlan_filtering 1` le 18/11.

## Problèmes rencontrés et solutions

- `ifreload` introuvable après `su` sans tiret → utiliser `su -`.
- Règle NAT coupée sur deux lignes au collage → vérifier avec `cat -A`.
- CT100 sans IP enregistrée → corriger avec `pct set`, puis arrêter et redémarrer.
- Erreur de hotplug VLAN sur `vmbr2` → rendre le bridge VLAN-aware et modifier les cartes VM éteintes.

## Compétences mobilisées

Linux bridge, routage IPv4, NAT, VLAN-aware, diagnostic avec `pct` et `ip`.
