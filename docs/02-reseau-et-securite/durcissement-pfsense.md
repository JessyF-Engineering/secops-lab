# Durcissement et qualification pfSense

> État au 28/12/2026 : Démarche de durcissement en cours. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Réduire les accès administratifs et préparer la validation finale de la politique réseau.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

- Limiter l'administration aux réseaux et comptes autorisés.
- Revoir les règles temporaires et les exceptions à partir de la matrice des flux.
- Vérifier les réglages WAN appropriés au réseau de transit privé, la journalisation et l'ordre des règles.
- Prévoir des sauvegardes de configuration chiffrées hors dépôt public et une procédure de restauration.
- Conserver une console de secours lors des modifications.

## Vérification

L'accès VPN vers les VLAN et les flux SSH utiles ont été testés. Une revue de sécurité complète et une recette de refus sont à réaliser avant toute ouverture de service.

## Problèmes rencontrés et solutions

La modification de règles peut couper l'administration ; préparer les tests, garder un accès hors bande et appliquer les changements progressivement.

## Compétences mobilisées

Durcissement, contrôles d'accès, gestion des changements, sécurité opérationnelle.
