# Création du conteneur de test Debian

> État au 28/12/2026 : Sortie Internet validée le 09/11.

## Objectif

Valider le NAT et le routage avant de déployer les services.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

1. Télécharger le template Debian 13 dans le stockage local de Proxmox.
2. Créer CT100 : 1 vCPU, 512 Mio RAM, 8 Gio disque.
3. Connecter `eth0` à `vmbr1` avec une adresse statique du réseau de transit, sa passerelle et un résolveur DNS.
4. Démarrer le conteneur puis contrôler la route et les interfaces.

## Vérification

```bash
pct config 100
pct exec 100 -- ip -br a
pct exec 100 -- ip route
```
Traceroute vers `1.1.1.1` : destination atteinte le 09/11 via l'hôte et le réseau de l'hébergeur.

## Problèmes rencontrés et solutions

| Problème | Correction |
|---|---|
| `eth0` DOWN / route absente | Corriger les paramètres IP/gateway enregistrés par Proxmox |
| `Nexthop has invalid gateway` à chaud | Contrôler `pct config`, effectuer arrêt/démarrage complet |
| Sortie Internet fonctionnelle mais ping de l'hôte refusé | Distinguer règles d'entrée et trafic routé |

## Compétences mobilisées

LXC, Proxmox, configuration IPv4, NAT, diagnostic réseau.
