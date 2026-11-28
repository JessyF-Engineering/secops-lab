# Installation de Proxmox sur Scaleway

## Objectif

Documenter l’installation de Proxmox VE 9 sur un serveur dédié Scaleway et sa maintenance de base.

## Étapes

1. Se connecter au serveur avec VS Code Remote - SSH.
2. Passer administrateur avec `su -` lorsque nécessaire.
3. Installer/configurer Proxmox VE 9 sur Debian 13.
4. Corriger les dépôts APT : désactiver le dépôt Enterprise sans abonnement et utiliser `pve-no-subscription`.
5. Vérifier l’interface d’administration sur le VPN : `https://10.10.10.1:8006`.
6. Conserver l’interface publique et `vmbr0` intacts pendant les changements réseau.
7. Prévoir comptes nominatifs, durcissement SSH et mises à jour après validation de l’accès de secours.

## Vérification

```bash
pveversion
apt update
ip -br a
ip route
```

Vérifier l’interface web et la disponibilité de la console de secours Scaleway. Le journal ne confirme pas l’exécution du `full-upgrade` final.

## Problèmes rencontrés et solutions

- `apt update` : erreur HTTP 401 sur le dépôt Enterprise → sauvegarde des fichiers de dépôt puis activation de `pve-no-subscription`.
- `sudo` absent pour l’utilisateur `lab` → `su -` ; installer/configurer sudo si nécessaire.
- Ne pas modifier `vmbr0` sans accès console : risque de perte de connexion.
