# VPN WireGuard pour l’administration

## Objectif

Limiter l’accès d’administration à un tunnel VPN chiffré sans exposer publiquement l’interface Proxmox.

## Étapes

1. Installer WireGuard : `apt install -y wireguard`.
2. Générer une paire de clés par appareil ; ne jamais publier les clés privées.
3. Configurer `/etc/wireguard/wg0.conf` : serveur `10.10.10.1/24`, port UDP `51820` et un `[Peer]` par client.
4. Activer : `systemctl enable --now wg-quick@wg0`.
5. Configurer les clients Windows avec leurs propres clés, un `Endpoint` correspondant au serveur, `PersistentKeepalive = 25` et `AllowedIPs` adaptés.
6. Le 20/12, les réseaux VLAN ont été ajoutés aux `AllowedIPs` du client (`10.20.0.0/16`), en complément du réseau VPN. Le routage via pfSense est documenté dans [Routage entre le VPN et les VLAN](../02-reseau-et-securite/routage-inter-vlan.md).
7. Protéger la configuration : `chmod 600 /etc/wireguard/wg0.conf`.
8. La migration du VPN vers pfSense est envisagée plus tard, pas réalisée.

## Vérification

```bash
wg show
systemctl status wg-quick@wg0
journalctl -u wg-quick@wg0
```

Vérifier le handshake, les IP uniques des pairs et l’accès à `https://10.10.10.1:8006`. Les pings depuis le PC connecté au VPN vers les VLAN ont fonctionné le 20/12 ; la recette complète de sécurité reste distincte.

## Problèmes rencontrés et solutions

- Éviter les doublons d’adresse entre pairs en contrôlant les `AllowedIPs` serveur.
- Éviter de couper l’accès public avant validation complète du VPN et de la console de secours.
- Les clés privées et l’endpoint réel ne doivent jamais figurer dans Git.

## Compétences mobilisées

VPN chiffré, gestion des pairs et des routes, diagnostic des tunnels.
