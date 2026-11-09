Proxy d’authentification et d’autorisation devant un Elasticsearch self-hosted, avec un assistant IA prévu dans Kibana via un plugin minimal. Open source — licence Apache-2.0.

> **Périmètre actuel (jalon 1)** — authentification (OIDC, LDAP/AD, JWT M2M, Kerberos), ACL en lecture seule, audit JSON, quotas, relais Elasticsearch avec `es-security-runas-user`, image Docker et binaire systemd. Kibana Cloud est hors scope.

## Pourquoi

Certaines fonctions de sécurité d’Elasticsearch (LDAP / Active Directory, SSO, audit) sont réservées aux offres payantes. Ce projet les apporte devant Elasticsearch, sans toucher au code Elastic ni à sa vérification de licence.

- Un seul chemin vers Elasticsearch : le proxy.
- Identité résolue hors d’Elastic (OIDC, LDAP, JWT, Kerberos).
- Décision d’accès déclarative (ACL fail-closed, lecture seule).
- Impersonation upstream via un compte de service + `es-security-runas-user` — le mot de passe de l’utilisateur n’atteint jamais Elasticsearch.

## Principes

- **Deny by default** : toute route ou action non reconnue est refusée.
- **Droits de l’utilisateur** : l’IA n’a jamais plus de droits que la personne connectée.
- **Lecture seule** : tout ce que l’IA génère reste en lecture seule. Les règles ACL ne peuvent accorder que `read`.
- **Transparence** : la requête générée est toujours visible et rejouable.
- **Self-hosted** : Kibana self-hosted uniquement. Elastic Cloud est hors scope.

## Roadmap

| Jalon | Contenu | Livrable |
|---|---|---|
| 1 (Auth) | OIDC, LDAP/AD, ACL, audit, secrets, relais ES | Proxy utilisable seul devant Elasticsearch |
| 2 (Ask) | Assistant IA, plugin Kibana, teams & spaces | Page « Ask » dans Kibana |
| 3 (MCP) | Serveur MCP, analyse de logs | Accès MCP + analyse IA d’un log ciblé |

Versions cibles : Elasticsearch et Kibana **8.19**. Une variante 9.x viendra ensuite.