# Routage entre le VPN et les VLAN

> État au 28/12/2026 : Connectivité depuis le poste VPN validée le 20/12. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Joindre les réseaux du lab depuis le VPN sans ajouter l'hôte Proxmox à chaque VLAN.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

1. Activer le forwarding IPv4 sur Proxmox avec `net.ipv4.ip_forward=1`, dans `/etc/sysctl.d/99-forward.conf` pour la persistance.
2. Définir sur Proxmox une route vers le bloc des VLAN via la passerelle WAN pfSense.
3. Vérifier le chemin retour vers le réseau VPN côté pfSense, ainsi que la politique WAN adaptée au transit privé.
4. Ajouter les réseaux VLAN aux `AllowedIPs` du client WireGuard et définir les autorisations nécessaires, avec journalisation.

Exemple de contrôles non destructifs :

```bash
sysctl net.ipv4.ip_forward
ip route
ip route get <IP_DANS_UN_VLAN>
```

Le routage permet le chemin ; il n'accorde pas les droits d'accès à lui seul.

## Vérification

Le 20/12, les pings depuis le PC connecté au VPN vers les VLAN ont fonctionné. Tester le chemin retour, la persistance après redémarrage et les services autorisés, indépendamment d'ICMP.

## Problèmes rencontrés et solutions

`sysctl` introuvable avec un environnement utilisateur incomplet : utiliser `su -`. Un trafic issu du VPN pouvait être rejeté par les contrôles WAN du transit privé ; diagnostic avec le journal pfSense et adaptation des règles.

## Compétences mobilisées

Routage IPv4, chemins aller-retour, WireGuard AllowedIPs, journalisation, dépannage.
