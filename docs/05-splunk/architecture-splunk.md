# Architecture cible Splunk Enterprise

> État au 28/12/2026 : Conception et parcours d'administration préparés.

## Objectif

Construire un environnement de formation à l'administration de Splunk Enterprise.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

Le VLAN 20 est réservé à Splunk. Le 19/12, le dossier d'étude Splunk Enterprise Admin (30 chapitres, 26 semaines) a été adapté au domaine du lab.

La cible prévoit : indexer pour indexer les événements, search head pour les recherches, deployment server pour déployer les applications aux forwarders, heavy forwarder selon les besoins de traitement, universal forwarders sur les sources, et gestion de la licence. Le dimensionnement et les flux précis seront documentés lors du déploiement.

## Vérification

La planification est documentée ; aucun déploiement de ces composants n'est confirmé par ce journal. Compléter la recette de collecte et de recherche après installation.

## Problèmes rencontrés et solutions

Séparer les fonctions permet de les étudier progressivement et d'éviter de confondre conception et installation effective.

## Compétences mobilisées

Architecture SIEM, planification, gestion des composants Splunk.
