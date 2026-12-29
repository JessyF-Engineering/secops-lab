# Installation de pfSense sur Proxmox

## Objectif

Installer pfSense CE comme routeur et pare-feu virtuel entre le WAN privé et les VLAN du lab.

## Étapes

1. Créer la VM 101 `FW-pfsense`.
2. Installer pfSense CE (Community Edition).
3. Configurer `vtnet0` (WAN) en statique `10.0.0.2/24`, passerelle `10.0.0.1`, DNS `1.1.1.1`.
4. Raccorder la seconde carte `vtnet1` à `vmbr2` (LAN).
5. Configurer le LAN temporaire `10.20.0.1/24` pour l’administration.
6. Créer une VM Windows d’administration sur `vmbr2` pour accéder à l’interface web.
7. Adapter la configuration WAN au transit privé (réalisé le 20/12), avec filtrage explicite et journalisation ; contrôler les paramètres d’offload réseau.
8. Vérifier les contrôles d'administration et sauvegarder les configurations hors dépôt public.

## Vérification

- Console pfSense : vérifier `WAN -> vtnet0`, `LAN -> vtnet1`.
- Depuis le LAN : ouvrir `https://10.20.0.1` avant migration vers MGMT.
- Vérifier le ping WAN vers `10.0.0.1` et `1.1.1.1`.
- L'accès VPN vers les VLAN a été validé le 20/12 ; le serveur web a effectué ses mises à jour le 27/12. Ces observations ne remplacent pas une recette exhaustive.

## Problèmes rencontrés et solutions

- DHCP proposé sur WAN mais absent de `vmbr1` → configurer une IP statique.
- Une seule carte détectée initialement → ajouter la carte LAN sur `vmbr2`.
- `vmbr2` non appliqué → `ifreload -a` avant de connecter la VM.
- Console AZERTY/QWERTY → utiliser le pavé numérique ou l’interface web.
- Risque d’accès coupé par le firewall → garder la console noVNC.

## Compétences mobilisées

Déploiement pfSense CE, interfaces virtuelles, routage et administration d'un pare-feu.
