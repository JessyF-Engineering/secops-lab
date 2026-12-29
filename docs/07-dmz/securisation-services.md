# Sécurisation du serveur web et des accès

> État au 28/12/2026 : Contrôles hôte et durcissement Nginx mis en œuvre.

## Objectif

Réduire la surface d'exposition du serveur de blog.

## Prérequis

Accès d’administration autorisé et environnement de test disponible.

## Étapes

- SSH via bastion et clé publique ; limitation des sources SSH par UFW et désactivation de l'authentification par mot de passe sur le serveur web.
- Masquage de la version Nginx avec `server_tokens off`.
- En-têtes HTTP : `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` et `Content-Security-Policy`.
- Restriction aux méthodes GET et HEAD pour le site statique ; interdiction des fichiers cachés.
- Test privé du site par tunnel ; revue de sécurité nécessaire avant exposition Internet.

Le dépôt ne reproduit pas le fichier de configuration Nginx actif ; les directives précises doivent être adaptées et validées selon le contenu du site.

## Vérification

- Test sans clé sur web01 : `Permission denied (publickey)` le 27/12.
- SSH, UFW et IP du serveur web conservés après redémarrage.
- L'aperçu durci a été consulté par tunnel le 28/12.
- Vérifier en recette `sshd -t`, `nginx -t`, les en-têtes HTTP et les méthodes autorisées ; aucun test exhaustif des en-têtes n'est consigné.

## Problèmes rencontrés et solutions

| Incident | Solution |
|---|---|
| SSH ne démarre pas | `sshd -t` a identifié une faute dans une directive ; correction du fichier |
| `Missing privilege separation directory` | Création du répertoire d'exécution nécessaire et redémarrage du service, puis vérification |
| Règle UFW inefficace | Correction de l'adresse source de la règle |
| CSP bloque les scripts inline | Externaliser les scripts et adapter le code à la politique |

## Compétences mobilisées

SSH, UFW, durcissement HTTP, CSP, contrôles d'accès, diagnostic.
