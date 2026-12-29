# Tests DHCP

> État au 28/12/2026 : Validation VLAN 10 recensée.

## Objectif

Vérifier l'attribution automatique des paramètres réseau sans confondre configuration et preuve.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

1. Raccorder une VM de test au VLAN adéquat ; renouveler le bail.
2. Vérifier IP, masque, DNS et passerelle contre le plan.
3. Vérifier le bail côté pfSense et tester la passerelle.
4. Répéter pour chacun des sept VLAN si DHCP est prévu.

| VLAN | État du test |
|---|---|
| 10 | Bail et passerelle validés selon la documentation existante |
| 20 à 70 | Tests DHCP individuels non consignés |

## Vérification

Le test initial VLAN 10 est confirmé par l'ancienne documentation. Consigner les résultats par interface avant de clore la recette.

## Problèmes rencontrés et solutions

Le bastion avait repris une adresse DHCP au redémarrage : les serveurs d'infrastructure à IP fixe doivent être configurés pour conserver leur adresse.

## Compétences mobilisées

DHCP, qualification, inventaire.
