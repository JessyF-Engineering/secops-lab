# Architecture DMZ et accès administratifs

> État au 28/12/2026 : Serveur de prévisualisation privé déployé.

## Objectif

Héberger un service web dans une zone distincte et contrôler le chemin d'administration.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

- VLAN 40 : VM Ubuntu `web01`, hostname `dmz-web`, IP fixe et passerelle DMZ.
- VLAN 10 : bastion `jumpbox` sur lequel transite l'accès SSH.
- pfSense contrôle les flux entre zones ; UFW est activé sur les hôtes Linux.
- La consultation du blog se fait via un tunnel SSH local, sans publication Internet.

```mermaid
flowchart LR
 A[PC admin via VPN] --> J[Bastion MGMT]
 J -->|SSH ProxyJump| W[web01 DMZ]
 W --> N[Nginx blog statique]
```

Voir [bastion](../02-reseau-et-securite/bastion-ssh.md) et [serveur web](serveur-web.md).

## Vérification

- Réseau web01, SSH depuis le bastion et page Nginx validés le 27/12.
- Blog de prévisualisation accessible par tunnel le 28/12.
- Recette de segmentation et qualification avant ouverture externe à compléter.

## Problèmes rencontrés et solutions

Une erreur de source dans une règle UFW a été diagnostiquée puis corrigée. La consultation via tunnel permet de tester le site sans ouvrir de port web public.

## Compétences mobilisées

DMZ, architecture réseau, bastion, défense en profondeur.
