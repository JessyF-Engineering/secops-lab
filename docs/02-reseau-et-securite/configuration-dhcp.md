# Configuration des services DHCP

> État au 28/12/2026 : VLAN 10 validé précédemment ; recette des autres segments à compléter. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Distribuer les paramètres réseau aux VM qui utilisent le DHCP.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

1. Assigner et activer l'interface VLAN dans pfSense avec une IPv4 statique.
2. Configurer le service DHCP sur cette interface ; plage initiale `.100` à `.200`.
3. Raccorder la VM au bon VLAN Tag et renouveler le bail.
4. Réserver les adresses fixes des serveurs hors du pool ou via des réservations cohérentes.

## Vérification

Sur Windows :

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

Contrôler le bail dans pfSense. Le VLAN 10 a été validé dans la documentation existante ; les tests détaillés des VLAN 20–70 ne sont pas consignés.

## Problèmes rencontrés et solutions

L'onglet DHCP absent se résout en vérifiant l'activation et l'IPv4 de l'interface. Après redémarrage du bastion, une adresse DHCP avait remplacé l'IP temporaire ; une configuration Netplan persistante a corrigé le problème.

## Compétences mobilisées

DHCP, baux, adressage statique/dynamique, diagnostic.
