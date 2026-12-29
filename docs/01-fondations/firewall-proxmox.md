# Pare-feu Proxmox

## Objectif

Protéger l’hôte Proxmox contre les accès non autorisés depuis Internet tout en conservant l’accès VPN.

## Étapes

1. Garder la console Scaleway et une session SSH de secours ouvertes.
2. Définir la politique entrante `DROP` et sortante `ACCEPT` au niveau Datacenter.
3. Autoriser le port UDP `51820` pour WireGuard.
4. Autoriser le trafic d’administration provenant du VPN via `wg0` et `10.10.10.0/24`.
5. Prévoir temporairement une règle SSH depuis une IP d’administration autorisée.
6. Activer le firewall Datacenter et nœud, puis tester avant de retirer la règle de secours.
7. Ne pas ouvrir globalement `vmbr1` vers l’hôte : n’autoriser que les services nécessaires (ICMP si souhaité).

Voir `configs/proxmox/cluster.fw.example` : **exemple à adapter**, pas une copie certifiée de la configuration active.

## Vérification

```bash
pve-firewall status
pve-firewall compile
```

- VPN actif : accès à Proxmox et SSH via `10.10.10.1`.
- Valider les refus attendus depuis l’extérieur et vérifier les accès nécessaires via le VPN. Les contrôles opérationnels détaillés restent privés.

## Problèmes rencontrés et solutions

- Une règle trop restrictive peut couper l’administration : garder la console Scaleway.
- Le 09/11, le conteneur CT100 pouvait sortir sur Internet mais ne pouvait pas pinguer `10.0.0.1` : le firewall de l’hôte bloquait l’ICMP entrant.
- Une autorisation ICMP limitée a été étudiée ; distinguer trafic vers l'hôte et trafic routé.

## Compétences mobilisées

Filtrage réseau, accès hors bande, diagnostic ICMP, gestion prudente des changements.
