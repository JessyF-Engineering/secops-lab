# Poste Windows d’administration

> État au 28/12/2026 : Créé le 18/11 et accès pfSense validé.

## Objectif

Administrer pfSense depuis un poste Windows raccordé au LAN.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

Créer `admin-win` avec machine q35, BIOS OVMF/UEFI, disque EFI, TPM 2.0, SATA 64 Gio, CPU type host (2 cœurs), 4 Gio RAM et carte Intel E1000 sur `vmbr2`. Initialement, la carte n'était pas taguée et rejoignait le LAN temporaire. Démarrer la VM Windows 11 via noVNC et accéder à l'interface web de pfSense. Pour migrer au VLAN MGMT, préparer le DHCP et les règles avant de changer le tag VM éteinte.

## Vérification

Accès à l'interface web confirmé le 18/11. L'affectation finale du poste au VLAN MGMT doit être vérifiée séparément.

## Problèmes rencontrés et solutions

Le clavier console interprétait l'AZERTY en QWERTY : accès web depuis la VM. L'ajout d'un tag a échoué avant activation du mode VLAN-aware sur le bridge.

## Compétences mobilisées

Virtualisation Windows, UEFI/TPM, interfaces réseau et administration pfSense.
