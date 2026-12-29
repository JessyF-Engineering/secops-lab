# Tests d'isolation et contrôle des accès

> État au 28/12/2026 : Recette de sécurité globale à compléter.

## Objectif

Prouver que seuls les flux autorisés sont possibles.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

| Scénario | Attendu | État |
|---|---|---|
| VPN → bastion en SSH | Autorisé pour l'administration | Connexion positive testée |
| Bastion → web01 en SSH | Autorisé | ProxyJump testé |
| web01 : SSH sans clé | Refusé | Refus publickey observé |
| Source non habilitée → administration | Refusé selon la matrice | À qualifier |
| Zone non autorisée → service DATA | Refusé | À qualifier |
| Blog testé via tunnel SSH | Autorisé dans le contexte privé | Testé |

Compléter les tests négatifs sur les interfaces concernées et vérifier les logs de rejet. Les paramètres et résultats sensibles ne sont pas publiés dans le dépôt.

## Vérification

Les tests SSH positifs et un refus d'authentification sans clé sont consignés. Ils ne constituent pas une preuve d'isolation complète des VLAN.

## Problèmes rencontrés et solutions

Les tests de connectivité positive ne remplacent pas les tests de refus ; vérifier aussi les règles hôte et les flux de retour.

## Compétences mobilisées

Tests positifs/négatifs, contrôle des habilitations, filtrage.
