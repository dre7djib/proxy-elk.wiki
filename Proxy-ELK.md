# Proxy ELK

Proxy d’authentification et d’autorisation devant un Elasticsearch self-hosted, avec un assistant IA prévu dans Kibana via un plugin minimal. Open source — licence Apache-2.0.

> **Périmètre actuel (jalon 1)** — authentification (OIDC, LDAP/AD, JWT M2M, Kerberos), ACL en lecture seule, audit JSON, quotas, relais Elasticsearch avec `es-security-runas-user`, image Docker et binaire systemd. Kibana Cloud est hors scope.