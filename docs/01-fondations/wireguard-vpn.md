# VPN WireGuard pour l’administration

## Objectif

Limiter l’accès d’administration à un tunnel VPN chiffré sans exposer publiquement l’interface Proxmox.

## Étapes

1. Installer WireGuard : `apt install -y wireguard`.
2. Générer une paire de clés par appareil ; ne jamais publier les clés privées.
3. Configurer `/etc/wireguard/wg0.conf` : serveur `10.10.10.1/24`, port UDP `51820` et un `[Peer]` par client.
4. Activer : `systemctl enable --now wg-quick@wg0`.
5. Configurer les clients Windows avec leurs propres clés, un `Endpoint` correspondant au serveur, `PersistentKeepalive = 25` et `AllowedIPs` adaptés.
6. Pour joindre le réseau des VM depuis le VPN, inclure `10.0.0.0/24` côté client si le routage et les règles le permettent.
7. Protéger la configuration : `chmod 600 /etc/wireguard/wg0.conf` (à confirmer).
8. La migration du VPN vers pfSense est envisagée plus tard, pas réalisée.

## Vérification

```bash
wg show
systemctl status wg-quick@wg0
journalctl -u wg-quick@wg0
```

Vérifier le handshake, les IP uniques des pairs et l’accès à `https://10.10.10.1:8006`. Vérifier séparément le routage vers les VLAN, qui n’est pas encore validé.

## Problèmes rencontrés et solutions

- Risque de doublon d’IP client : le journal relève `.3` pour le PC alors que `.2` était prévu ; vérifier les `AllowedIPs` serveur et les pairs.
- Éviter de couper l’accès public avant validation complète du VPN et de la console de secours.
- Les clés privées et l’endpoint réel ne doivent jamais figurer dans Git.
