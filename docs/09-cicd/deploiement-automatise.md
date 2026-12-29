# Déploiement automatisé du blog

> État au 28/12/2026 : Objectif planifié, déploiement manuel effectué.

## Objectif

Automatiser le déploiement du blog statique tout en préservant la traçabilité et le retour arrière.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

Le 28/12, le site statique a été copié manuellement avec SCP et décompressé sur web01. La cible suivante, non encore réalisée, prévoit :
1. Construire un artefact versionné dans une chaîne de déploiement.
2. Vérifier son intégrité et la provenance de la release avant transfert.
3. Déployer vers un répertoire de version distinct puis activer après tests.
4. Conserver une version précédente pour permettre un retour arrière.
5. Documenter l'identité de déploiement et les permissions minimales.

## Vérification

La prévisualisation privée du site déployé manuellement a réussi ; aucun pipeline ni mécanisme de release signée n'est confirmé.

## Problèmes rencontrés et solutions

Le contrôle avant activation limite le risque de publier un site cassé ; la CSP nécessite notamment de tester les scripts du blog.

## Compétences mobilisées

Planification CI/CD, gestion d'artefacts, rollback, durcissement du déploiement.
