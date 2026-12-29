# DNS du domaine et résolution de noms

> État au 28/12/2026 : Résolveur interne recensé et utilisé par les VM Linux.

## Objectif

Assurer la résolution du domaine interne et distinguer résolution DNS et connectivité réseau.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

- Le contrôleur `dc01` est référencé comme résolveur du lab ; le serveur web et le bastion ont reçu une configuration DNS selon leur rôle.
- Les paramètres exacts des zones et redirecteurs DNS ne sont pas détaillés dans le journal et devront être documentés.
- Vérifier la résolution des noms internes et externes, puis la publication des enregistrements SRV AD en cohérence avec la politique de filtrage.

## Vérification

Le 27/12, la résolution externe a été constatée lors du dépannage de `web01`. Exemples de vérification : `dig example.com`, `dig _ldap._tcp.dc._msdcs.secops.lab SRV` et `nslookup` depuis Windows. Le succès du DNS AD (SRV) reste à consigner.

## Problèmes rencontrés et solutions

`ping google` échouait alors que `dig` et `ping google.com` fonctionnaient : utiliser un FQDN pour ne pas confondre résolution et routage.

## Compétences mobilisées

DNS, FQDN, dépannage de la résolution, AD.
