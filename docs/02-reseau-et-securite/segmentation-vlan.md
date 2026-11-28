# VLAN et règles de pare-feu pfSense

## Objectif

Segmenter les réseaux du lab et préparer des règles limitant les communications entre VLAN.

## Étapes

1. Sur `vmbr2`, activer le mode VLAN-aware.
2. Dans pfSense, créer les VLAN 10, 20, 30, 40, 50, 60 avec parent `vtnet1`.
3. Assigner les interfaces, les activer et fixer les adresses `10.20.N.1/24`.
4. Configurer le DHCP `.100–.200` par VLAN.
5. Sur les cartes des VM, appliquer le VLAN Tag correspondant ; laisser la carte LAN pfSense sans tag (trunk).
6. Pendant les premiers tests, utiliser une règle provisoire `Pass / Any` par VLAN.
7. Après validation, remplacer ces règles par une politique de moindre privilège : DNS vers les résolveurs autorisés, accès Internet nécessaire et exceptions inter-VLAN explicites (AD, Splunk, administration).
8. Prévoir un alias `RFC1918` si utile ; ne pas bloquer sans exception les flux indispensables vers les réseaux privés.

**État au 24/11 :** les 6 VLAN sont configurés dans pfSense, mais les règles `Pass Any` provisoires ne constituent pas une isolation effective.

## Vérification

- VLAN 10 : DHCP `10.20.10.100` et passerelle `10.20.10.1` validés le 23/11 ; ping opérationnel après correction des règles.
- VLAN 20–60 : vérifier individuellement DHCP, ping de passerelle, DNS, Internet et isolation inter-VLAN.
- Tester aussi qu’un VLAN non autorisé ne peut pas accéder à l’administration de Proxmox.

## Problèmes rencontrés et solutions

- Ping VLAN 10 bloqué malgré DHCP → règle pfSense en TCP uniquement ; passer provisoirement en `Any` pour tester ICMP.
- Ping vers Windows bloqué → autoriser ICMPv4 entrant dans le pare-feu Windows si nécessaire.
- Onglet DHCP absent → activer l’interface et définir une IPv4 statique puis Apply Changes.
- Accès web perdu après ajout de VLAN → utiliser console noVNC et LAN temporaire comme secours.
