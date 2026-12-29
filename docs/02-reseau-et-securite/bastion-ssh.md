# Bastion SSH et accès d’administration

> État au 28/12/2026 : Installé et utilisé pour accéder au serveur web. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Centraliser les accès d'administration Linux à la DMZ à travers un point de passage contrôlé.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

1. Créer une VM `jumpbox` sous Ubuntu Server 22.04 dans le VLAN MGMT.
2. Configurer une IPv4 fixe via Netplan, en conservant une console de secours ; maîtriser la configuration réseau générée par cloud-init.
3. Autoriser les flux SSH nécessaires du réseau VPN vers le bastion puis du bastion vers le serveur web dans pfSense.
4. Installer la clé **publique** dans `authorized_keys` du compte autorisé ; conserver la clé privée sur le poste. Utiliser `IdentityFile` si son nom n'est pas celui attendu par défaut.
5. Activer UFW et limiter SSH aux sources autorisées. Configurer l'authentification SSH par clé et vérifier sa valeur effective avant de fermer la session de secours.
6. Configurer un alias local SSH et `ProxyJump` vers la DMZ. Exemple générique côté client :

```sshconfig
Host jumpbox
    HostName <IP_PRIVEE_BASTION>
    User <COMPTE_AUTORISE>
    IdentityFile ~/.ssh/<CLE_PRIVEE_LOCALE>

Host web01
    HostName <IP_PRIVEE_WEB>
    User <COMPTE_AUTORISE>
    IdentityFile ~/.ssh/<CLE_PRIVEE_LOCALE>
    ProxyJump jumpbox
```

Ne jamais copier la clé privée sur le bastion. Le fichier réel et les identifiants ne sont pas publiés.

## Vérification

- 23/12 : première connexion SSH au bastion.
- 26/12 : connexion par clé réussie et alias local créé.
- 27/12 : adresse persistante configurée, UFW activé et accès testé ; ProxyJump vers la DMZ utilisé.
- Contrôles de recette : `ip -br a`, `sudo ufw status`, `sudo sshd -t`, `sudo sshd -T` ; tester depuis une nouvelle session et après redémarrage.

## Problèmes rencontrés et solutions

| Symptôme | Diagnostic | Correction |
|---|---|---|
| Installateur Ubuntu en échec avec 1 Gio | Mémoire insuffisante pendant l'installation | Prévoir 2 Gio pendant l'installation (solution proposée) |
| Clé non sélectionnée | Nom de clé non standard | Spécifier IdentityFile ou `ssh -i` |
| Perte de réseau après redémarrage | Adresse temporaire remplacée par DHCP | Fixer l'adresse dans Netplan et contrôler cloud-init |

La gestion des comptes locaux nominatifs est une étape suivante ; ils ne sont pas automatiquement les comptes AD.

## Compétences mobilisées

SSH, authentification asymétrique, bastion, ProxyJump, UFW, Netplan, diagnostic Linux.
