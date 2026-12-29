# Tests de connectivité

> État au 28/12/2026 : Plusieurs tests positifs documentés.

## Objectif

Valider séparément le réseau, le routage, la résolution et les services.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

| Date | Test | Résultat consigné |
|---|---|---|
| 09/11 | CT100 vers Internet (traceroute) | Réussi |
| 18/11 | Vérification du trunk (`vlan_filtering`) | 1 |
| 23/11 | Serveur du VLAN 10 vers passerelle | Réussi selon documentation existante |
| 20/12 | PC via VPN vers VLAN | Pings réussis, destinations détaillées non consignées |
| 23–27/12 | SSH au bastion | Réussi |
| 27/12 | SSH vers web01 via ProxyJump | Réussi |
| 27/12 | DNS externe depuis web01 | Résolution constatée |
| 27–28/12 | Nginx puis blog via tunnel SSH | Réussi |

Utiliser `ip -br a`, `ip route`, `ping`, `traceroute`, `dig` et `curl` ou les équivalents Windows selon le protocole concerné.

## Vérification

Résultats issus du journal, non de tests exécutés aujourd'hui. Pour reproduire la recette, enregistrer la date, source, destination, résultat et une preuve assainie.

## Problèmes rencontrés et solutions

Les erreurs ICMP, DNS et ssh doivent être traitées par couche : un ping réussi n'atteste pas l'accès au service et un ping refusé n'implique pas que le routage est absent.

## Compétences mobilisées

Recette réseau, maîtrise des outils de diagnostic.
