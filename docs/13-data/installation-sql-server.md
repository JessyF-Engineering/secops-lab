# Déploiement SQL Server dans le VLAN DATA

> État au 28/12/2026 : Installation rapportée le 07/12 ; détails de configuration à compléter.

## Objectif

Isoler les services de données sur un réseau fonctionnel dédié.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

- 05/12 : ajout du VLAN 70 DATA, passerelle `10.20.70.1`.
- 07/12 : installation de SQL Server sur `sql01` rapportée dans le journal.
- À documenter lors de la recette : système d'exploitation et version SQL, instance, mode d'authentification, règles d'accès, comptes applicatifs, bases de test et stratégie de sauvegarde (sans identifiants ou données réelles).

## Vérification

L'installation est recensée, mais aucun test de connexion SQL ni résultat de sauvegarde/restauration n'a été fourni. Préparer une connexion autorisée, une interrogation de test et un test de refus depuis une zone non autorisée.

## Problèmes rencontrés et solutions

Aucun incident SQL précis n'est consigné. Un blog statique ne nécessite pas de flux vers SQL ; les accès DATA doivent être justifiés par les applications.

## Compétences mobilisées

Segmentation DATA, administration de base de données (installation rapportée), préparation de recette.
