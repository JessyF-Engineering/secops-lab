# Politique de filtrage réseau

> État au 28/12/2026 : Flux d'administration implémentés ; qualification globale à compléter. Documentation technique issue du journal de bord ; les commandes ci-dessous servent à reproduire ou contrôler les opérations dans un environnement autorisé.

## Objectif

Limiter les communications entre fonctions selon le besoin et vérifier les barrières réseau et hôte.

## Prérequis

Accès d’administration autorisé au lab et connaissance du plan d’adressage.

## Étapes

- pfSense : contrôler les flux inter-zones sur l'interface d'entrée, selon source, destination, protocole et port.
- Les accès VPN vers le bastion et du bastion vers le web sont des cas d'usage SSH mis en place en décembre.
- UFW sur les serveurs Linux complète le filtrage pfSense par des restrictions au niveau hôte.
- Le DNS et les services d'identité requièrent des autorisations ciblées selon l'architecture ; ne pas appliquer un blocage global des plages privées sans exceptions nécessaires.
- Construire les règles à partir de la [matrice des flux](matrice-des-flux.md), vérifier les journaux et tester les communications interdites avant une publication.

## Vérification

Les accès SSH nécessaires ont été testés. La validation exhaustive de l'isolation et des règles effectives est distincte de ces tests et reste à compléter.

## Problèmes rencontrés et solutions

Un ping peut échouer alors qu'un autre protocole fonctionne : contrôler le protocole et les journaux au lieu d'élargir durablement une règle. Une règle de pare-feu local avec une IP source erronée a été corrigée sur le serveur web.

## Compétences mobilisées

Moindre privilège, pare-feu stateful, défense en profondeur, analyse de logs.
