# Active Directory Domain Services

> État au 28/12/2026 : Présence du domaine rapportée, procédure à compléter.

## Objectif

Centraliser la gestion des identités du lab dans un domaine Active Directory.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

Le journal de décembre mentionne le domaine `secops.lab` et son contrôleur `dc01` dans MGMT. Le rôle DNS interne est utilisé dans la configuration des VM Linux.

La procédure complète de promotion n'étant pas consignée, les actions suivantes sont des éléments de recette à documenter, non des actions déclarées réalisées :
- Capturer la configuration réseau statique et les rôles Windows Server.
- Documenter la promotion du contrôleur et la zone DNS du domaine.
- Vérifier le service AD DS, les enregistrements SRV et l'intégration d'un poste de test.

## Vérification

Le domaine et le contrôleur sont recensés. Tests AD, réplication éventuelle et intégration de postes non détaillés dans le journal. Exemples de contrôles à lancer sur le serveur autorisé : `Get-ADDomain`, `Get-ADDomainController`, `dcdiag`.

## Problèmes rencontrés et solutions

Les comptes AD ne correspondent pas automatiquement aux comptes locaux Linux : une VM non jointe au domaine a sa propre base d'utilisateurs et ses propres droits.

## Compétences mobilisées

Gestion d'identités, AD DS, DNS, administration Windows.
