# Déploiement des machines Linux

> État au 28/12/2026 : Deux VM Linux mises en œuvre en décembre.

## Objectif

Préparer des serveurs Linux dédiés, avec réseau persistant et administration contrôlée.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

| Machine logique | Système | Zone | Rôle |
|---|---|---|---|
| jumpbox | Ubuntu Server 22.04 | MGMT | Bastion SSH |
| web01 (hostname dmz-web) | Ubuntu | DMZ | Nginx et blog statique |

1. Créer la VM et raccorder sa carte au bridge avec le tag de sa zone.
2. Contrôler l'installation, configurer IPv4, passerelle et DNS.
3. Sur Ubuntu, enregistrer l'IP fixe dans Netplan et contrôler que cloud-init ne régénère pas une configuration concurrente.
4. Préparer SSH par clé et pare-feu local selon la fonction de la VM.
5. Vérifier les paramètres après redémarrage.

## Vérification

```bash
ip -br a
ip route
sudo netplan get
sudo ufw status
```
Le serveur web a conservé IP, SSH et UFW après mise à jour et redémarrage le 27/12. Le bastion a retrouvé l'accès après correction Netplan ; retester la persistance après redémarrage.

## Problèmes rencontrés et solutions

Installation Ubuntu bloquée avec 1 Gio de RAM : 2 Gio pendant l'installation proposés. Une IP définie avec `ip addr add` ne survit pas au redémarrage ; utiliser Netplan.

## Compétences mobilisées

Linux, VM, Netplan, cloud-init, administration SSH.
