# Configuration du trunk 802.1Q

> État au 28/12/2026 : Trunk configuré et contrôlé le 18/11. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Transporter plusieurs VLAN sur le bridge interne Proxmox.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

Dans le fichier réseau de l'hôte, le bridge interne est configuré ainsi (extrait de principe) :

```ini
auto vmbr2
iface vmbr2 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094
```

- Appliquer la configuration réseau en conservant une console de secours.
- Laisser la carte LAN pfSense sans VLAN Tag pour le trunk.
- Assigner les VLAN sur le parent `vtnet1` dans pfSense ; rattacher chaque VM par son tag Proxmox.
- Arrêter complètement la VM avant un changement de carte si le hotplug échoue.

## Vérification

```bash
ip -d link show vmbr2 | grep -o 'vlan_filtering [01]'
```
Résultat consigné : `vlan_filtering 1`. Le test de DHCP et de passerelle du VLAN 10 est documenté séparément.

## Problèmes rencontrés et solutions

Erreur `no physical interface on bridge 'vmbr2'` lors de la modification du tag : le bridge n'était pas VLAN-aware. Activation du filtrage VLAN, application et contrôle de l'état réel.

## Compétences mobilisées

802.1Q, trunk et port d'accès, Linux bridge, diagnostic Proxmox.
