# Idées futures

## Infrastructure as Code

- [ ] **Ansible** Outil d'automatisation de configuration. Aujourd'hui chaque VM est configurée à la main (installation de Docker, MySQL, nginx, création des utilisateurs...). Avec Ansible, toute cette configuration est décrite dans des fichiers YAML appelés "playbooks". Une seule commande recrée et configure toute l'infrastructure from scratch, sans intervention humaine. Idéal pour reconstruire rapidement après une panne ou déployer sur plusieurs serveurs.

- [ ] **Terraform** Outil de provisionnement d'infrastructure. Là où Ansible configure des machines existantes, Terraform les *crée*. Il décrit en code HCL quelles VMs créer, quels réseaux, quelles règles firewall... et les applique automatiquement. Avec VirtualBox en local, Ansible reste plus utile ; Terraform prend tout son sens sur des clouds (AWS, Azure, GCP).

## Observabilité

- [ ] **Grafana + Prometheus** Outils de monitoring. Prometheus collecte des métriques en temps réel sur toutes les machines et containers (CPU, RAM, nombre de requêtes HTTP, temps de réponse, espace disque...). Grafana affiche ces métriques sous forme de tableaux de bord visuels avec des graphiques. On peut aussi configurer des alertes automatiques (ex: "si le CPU dépasse 90% pendant 5 minutes, envoie un email").

## Haute disponibilité

- [ ] **Réplication MySQL** *(non prévu dans ce projet)* Mécanisme de synchronisation entre deux serveurs MySQL : un maître (master) qui reçoit les écritures, et un esclave (slave) qui recopie les données en temps réel. Si le maître tombe, l'esclave prend le relais sans perte de données. Nécessite une 2ème VM backend dédiée.


## Filtrage web employés

- [ ] **pfBlockerNG ou Squid + SquidGuard** sur pfSense, bloquer l'accès aux réseaux sociaux (Instagram, TikTok, X/Twitter...) et sites non professionnels pendant les horaires de bureau (ex: 9h–18h). pfBlockerNG fonctionne par listes de domaines et est natif à pfSense. SquidGuard est un proxy filtrant plus puissant qui permet des règles horaires précises et du filtrage par catégorie. Les deux peuvent être combinés.
