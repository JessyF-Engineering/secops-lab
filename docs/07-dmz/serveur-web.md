# Déploiement d’un serveur web Nginx

> État au 28/12/2026 : Nginx installé le 27/12 ; aperçu du blog testé le 28/12.

## Objectif

Héberger le blog technique du lab dans la DMZ et le consulter en privé.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

1. Préparer la VM Ubuntu `web01` (hostname `dmz-web`) avec réseau persistant dans le VLAN 40 et DNS interne.
2. Configurer les accès SSH via le bastion, le pare-feu local et l'authentification par clé.
3. Mettre à jour la VM puis redémarrer et vérifier les accès.
4. Installer Nginx ; créer `/var/www/secops-blog` et retirer le site par défaut.
5. Copier l'aperçu statique avec SCP puis le décompresser dans le répertoire du site.
6. Consulter le site depuis le poste d'administration avec une redirection locale :

```bash
ssh -L 8080:127.0.0.1:80 web01
```

Ouvrir `http://127.0.0.1:8080` sur le poste, le bloc `web01` utilisant ProxyJump.

## Vérification

```bash
sudo nginx -t
systemctl status nginx
curl -I http://127.0.0.1/
```

Nginx a servi la page depuis le tunnel le 27/12. L'aperçu du blog a été consulté le 28/12. La publication publique n'est pas réalisée.

## Problèmes rencontrés et solutions

Après `reload`, relancer le contrôle HTTP si l'ancienne configuration répond encore. Tester le DNS avec un FQDN complet ; `dig` a permis d'écarter un problème de résolution.

## Compétences mobilisées

Nginx, Linux, SCP, tunnel SSH, administration de service, DNS.
