# medibook-config

Dépôt de configuration centralisée du projet [MediBook](https://github.com/RadhwenT/medibook), lu par le **Config Server** (Spring Cloud Config, backend Git).

- `application.properties` : configuration commune à tous les micro-services
- `{nom-du-service}.properties` : configuration propre à chaque service
- `*-docker.properties` : valeurs du profil `docker` (adresses des conteneurs)

Ce dépôt est intégré au projet principal comme sous-module. Pour lancer l'application, suivre les commandes du [README de MediBook](https://github.com/RadhwenT/medibook#readme).
