# Documentation — Projet Nutrilab

## Glossaire

| Terme                                 | Définition                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VM** (Machine Virtuelle)            | Un ordinateur simulé à l'intérieur d'un vrai ordinateur. Un hyperviseur (ici VirtualBox) alloue des ressources matérielles (CPU, RAM, disque) à chaque VM. Plusieurs VMs peuvent tourner simultanément sur une seule machine physique, chacune isolée des autres.                                                                |
| **OS** (Système d'exploitation)       | Le logiciel de base qui fait fonctionner une machine : Windows, macOS, Linux... Chaque VM a son propre OS indépendant. Ici toutes les VMs tournent sous **Ubuntu Server** (Linux).                                                                                                                                               |
| **Docker**                            | Outil de conteneurisation. Un container Docker est une "boîte" isolée qui contient une application et tout ce dont elle a besoin pour fonctionner (code, dépendances, config). Contrairement à une VM, un container partage le noyau Linux de la machine hôte — il est donc beaucoup plus léger et démarre en quelques secondes. |
| **Container**                         | Instance en cours d'exécution d'une image Docker. Analogy : l'image est la recette, le container est le plat cuisiné.                                                                                                                                                                                                            |
| **nginx**                             | Serveur web et reverse proxy. Sert des fichiers statiques (HTML/CSS/JS) et redirige les requêtes vers d'autres services selon l'URL.                                                                                                                                                                                             |
| **pfSense**                           | Distribution Linux spécialisée en routage et sécurité réseau. Joue ici le rôle de routeur, pare-feu, serveur DNS et portail captif.                                                                                                                                                                                              |
| **NAT** (Network Address Translation) | Mécanisme qui traduit les adresses IP. Permet à des machines sur un réseau privé d'accéder à internet via une seule IP publique, et inversement de rediriger le trafic entrant vers la bonne machine interne.                                                                                                                    |

---

## Architecture générale

L'infrastructure repose sur trois machines virtuelles connectées via pfSense :

```
Internet (WAN)
  └── pfSense
        ├── DMZ        (10.0.1.x)  — Machine site public
        ├── Backend    (10.0.2.x)  — Machine API + admin
        └── LAN/Employés (192.168.10.x) — Machine employé
```

| Machine         | IP             | Rôle                         |
| --------------- | -------------- | ---------------------------- |
| DMZ             | 10.0.1.10      | Site public (nginx + Docker) |
| Backend         | 10.0.2.10      | API Express + site admin     |
| pfSense DMZ     | 10.0.1.254     | Passerelle réseau DMZ        |
| pfSense Backend | 10.0.2.254     | Passerelle réseau Backend    |
| pfSense LAN     | 192.168.10.254 | Passerelle réseau employés   |
| Employé         | 192.168.10.10  | Accès interne à l'admin      |

---

## Repos et services

**GHCR** (GitHub Container Registry) est le registre d'images Docker intégré à GitHub (`ghcr.io`). Les workflows GitHub Actions buildent et poussent les images dessus, puis Watchtower les récupère automatiquement depuis les VMs.

| Repo                   | Image GHCR                              | Port |
| ---------------------- | --------------------------------------- | ---- |
| `Nutrilab-site-public` | `ghcr.io/tdreser/nutrilab-site:latest`  | 80   |
| `Nutrilab-cote-admin`  | `ghcr.io/tdreser/nutrilab-admin:latest` | 8080 |
| `Nutrilab-Api`         | `ghcr.io/tdreser/nutrilab-api:latest`   | 3000 |

---

## 1. pfSense — Configuration réseau

### Interfaces

Créer quatre interfaces dans **Interfaces > Assignments** :

- `WAN` — interface NAT vers l'extérieur
- `DMZ` — réseau interne `10.0.1.0/24`
- `BACKEND` — réseau interne `10.0.2.0/24`
- `LAN` — réseau employés `192.168.10.0/24`

### Règles firewall

L'objectif est d'appliquer le **principe du moindre privilège** : chaque interface n'autorise que le trafic strictement nécessaire. pfSense bloque implicitement tout ce qui n'est pas explicitement autorisé.

**Firewall > Rules > WAN**

| Action | Proto | Source | Destination | Port | Description         |
| ------ | ----- | ------ | ----------- | ---- | ------------------- |
| Pass   | TCP   | any    | WAN address | 443  | HTTPS entrant → DMZ |
| Pass   | TCP   | any    | WAN address | 80   | HTTP entrant → DMZ  |

> Ces règles sont complétées automatiquement par pfSense lors de la création des NAT Port Forwards (règles NAT vers `10.0.1.10`).

**Firewall > Rules > LAN (Employés)**

| Action | Proto | Source  | Destination | Port    | Description                               |
| ------ | ----- | ------- | ----------- | ------- | ----------------------------------------- |
| Pass   | any   | LAN net | LAN address | any     | LAN → pfSense (DNS, portail captif, ICMP) |
| Pass   | TCP   | LAN net | any         | 80, 443 | LAN → Internet                            |
| Pass   | TCP   | LAN net | 10.0.2.10   | 443     | LAN → Admin + Portainer HTTPS             |
| Pass   | TCP   | LAN net | 10.0.1.10   | 80, 443 | LAN → Site public DMZ                     |
| Pass   | TCP   | LAN net | 10.0.2.10   | 8080    | LAN → Admin HTTP                          |

> La règle **LAN → pfSense** doit être en **première position**. Elle est indispensable pour que le DNS (UDP 53), le portail captif et les pings vers la passerelle fonctionnent.

**Firewall > Rules > DMZ**

| Action | Proto | Source  | Destination | Port    | Description                  |
| ------ | ----- | ------- | ----------- | ------- | ---------------------------- |
| Pass   | TCP   | DMZ net | any         | 80, 443 | DMZ → Internet (Docker pull) |
| Pass   | TCP   | DMZ net | 10.0.2.10   | 3000    | DMZ → API Backend            |

**Firewall > Rules > BACKEND**

| Action | Proto | Source      | Destination | Port    | Description                      |
| ------ | ----- | ----------- | ----------- | ------- | -------------------------------- |
| Pass   | TCP   | BACKEND net | any         | 80, 443 | BACKEND → Internet (Docker pull) |

### NAT — Port Forward (accès site public depuis Internet)

**Firewall > NAT > Port Forward** — ajouter deux règles :

| Interface | Proto | Dest. Port | Redirect IP | Redirect Port | Description |
| --------- | ----- | ---------- | ----------- | ------------- | ----------- |
| WAN       | TCP   | 80         | `10.0.1.10` | 80            | HTTP → DMZ  |
| WAN       | TCP   | 443        | `10.0.1.10` | 443           | HTTPS → DMZ |

### NAT Outbound — Hairpin NAT (accès depuis le réseau WAN)

Sans cette règle, les clients sur le même réseau que pfSense WAN (172.20.10.x) ne peuvent pas accéder au site — la réponse de 10.0.1.10 ne passerait pas par pfSense.

**Firewall > NAT > Outbound** :

1. Passer en mode **Hybrid Outbound NAT**
2. Ajouter une règle :

| Interface | Proto | Source           | Destination | Port    | Translation       | Description         |
| --------- | ----- | ---------------- | ----------- | ------- | ----------------- | ------------------- |
| DMZ       | TCP   | `172.20.10.0/28` | `10.0.1.10` | 80, 443 | Interface address | Hairpin NAT WAN→DMZ |

### Accès depuis un PC externe (hosts file)

Sur chaque machine qui doit accéder à `nutrilab.ynov` depuis l'extérieur, ajouter dans le fichier `hosts` :

**Linux/Mac** — `/etc/hosts` :

```
172.20.10.2   nutrilab.ynov
```

**Windows** — `C:\Windows\System32\drivers\etc\hosts` (Notepad en administrateur) :

```
172.20.10.2   nutrilab.ynov
```

---

## 2. Machine DMZ (10.0.1.10)

### Configuration réseau (Netplan)

```yaml
# /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  ethernets:
    enp0s3:
      addresses:
        - 10.0.1.10/24
      routes:
        - to: default
          via: 10.0.1.254
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

```bash
sudo netplan apply
```

### Installation Docker

```bash
sudo apt update
sudo apt install ca-certificates curl gnupg -y
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin -y
sudo systemctl enable --now docker
```

### Authentification GHCR

```bash
echo "VOTRE_TOKEN_GITHUB" | sudo docker login ghcr.io -u VOTRE_USERNAME --password-stdin
```

### Déploiement site public

```bash
mkdir ~/nutrilab-site && cd ~/nutrilab-site
```

Créer `docker-compose.yml` :

```yaml
services:
  site:
    image: ghcr.io/tdreser/nutrilab-site:latest
    container_name: nutrilab-site
    restart: unless-stopped
    ports:
      - "80:80"

  watchtower:
    image: containrrr/watchtower
    container_name: nutrilab-site-watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /root/.docker/config.json:/config.json:ro
    command: --interval 30 nutrilab-site
```

```bash
sudo docker compose up -d
```

---

## 3. Machine Backend (10.0.2.10)

### Configuration réseau (Netplan)

```yaml
# /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  ethernets:
    enp0s3:
      addresses:
        - 10.0.2.10/24
      routes:
        - to: default
          via: 10.0.2.254
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

```bash
sudo netplan apply
```

### Installation Docker

Mêmes commandes que pour la DMZ (voir section 2).

### Installation et configuration MySQL

```bash
sudo apt install mysql-server -y
```

Autoriser les connexions depuis les containers Docker :

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Modifier la ligne :

```
bind-address = 0.0.0.0
```

```bash
sudo systemctl restart mysql
```

Créer la base et l'utilisateur :

```bash
sudo mysql
```

```sql
CREATE DATABASE IF NOT EXISTS nutrilab CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'nutrilab'@'%' IDENTIFIED BY 'motdepasse';
GRANT ALL PRIVILEGES ON nutrilab.* TO 'nutrilab'@'%';
FLUSH PRIVILEGES;
EXIT;
```

### Déploiement API

```bash
mkdir ~/nutrilab-api && cd ~/nutrilab-api
```

Créer `.env` :

```env
DB_HOST=host.docker.internal
DB_PORT=3306
DB_USER=nutrilab
DB_PASSWORD=motdepasse
DB_NAME=nutrilab
ALLOWED_ORIGINS=
```

Créer `docker-compose.yml` :

```yaml
services:
  api:
    image: ghcr.io/tdreser/nutrilab-api:latest
    container_name: nutrilab-api
    restart: unless-stopped
    ports:
      - "3000:3000"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      DB_HOST: host.docker.internal
      DB_PORT: 3306
      DB_USER: nutrilab
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: nutrilab
      ALLOWED_ORIGINS: ${ALLOWED_ORIGINS:-}

  watchtower:
    image: containrrr/watchtower
    container_name: nutrilab-api-watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /root/.docker/config.json:/config.json:ro
    command: --interval 30 nutrilab-api
```

```bash
sudo docker compose up -d
```

### Déploiement Admin

```bash
mkdir ~/nutrilab-admin && cd ~/nutrilab-admin
```

Créer `docker-compose.yml` :

```yaml
services:
  admin:
    image: ghcr.io/tdreser/nutrilab-admin:latest
    container_name: nutrilab-admin
    restart: unless-stopped
    ports:
      - "8080:80"

  watchtower:
    image: containrrr/watchtower
    container_name: nutrilab-admin-watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /root/.docker/config.json:/config.json:ro
    command: --interval 30 nutrilab-admin
```

```bash
sudo docker compose up -d
```

---

## 4. Portail captif — Authentification employés

Le portail captif est configuré sur pfSense pour intercepter le trafic HTTP du réseau LAN (employés). À l'arrivée au bureau, l'employé ouvre un navigateur et est automatiquement redirigé vers une page de login avant d'accéder au réseau.

### Activation du portail

**Services > Captive Portal > Add**

| Paramètre                        | Valeur                  |
| -------------------------------- | ----------------------- |
| Zone name                        | `employes`              |
| Interface                        | LAN                     |
| Enable Captive Portal            | ✅                      |
| Idle timeout                     | 480 min                 |
| Hard timeout                     | 480 min                 |
| After authentication redirect to | `http://10.0.2.10:8080` |

### Authentification

- **Authentication Method** : Use an Authentication backend
- **Authentication Server** : Local Database

### Créer un utilisateur employé

**System > User Manager > Add** :

| Champ    | Valeur        |
| -------- | ------------- |
| Username | `margaux.c`   |
| Password | `12365478901` |

Puis assigner le privilège de connexion au portail :

- Cliquer sur l'utilisateur > **Effective Privileges > Add**
- Ajouter : **User - VPN - Captive Portal login**
- **Save**

### Flux d'accès employé

```
Employé allume son PC (VM LAN 192.168.10.x)
  └── Ouvre un navigateur → URL HTTP quelconque
        └── pfSense intercepte → page login portail captif
              └── Login avec margaux.c / 12365478901
                    └── Redirection automatique → http://10.0.2.10:8080 (site admin)
```

---

## 5. Portainer — Supervision Docker

Portainer CE est installé sur le Backend et permet de superviser les containers du Backend et de la DMZ depuis l'interface web.

### Portainer (Backend — 10.0.2.10)

```bash
mkdir ~/portainer && cd ~/portainer
```

Créer `docker-compose.yml` :

```yaml
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: unless-stopped
    ports:
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
```

```bash
sudo docker compose up -d
```

Interface accessible depuis la machine employé : **https://10.0.2.10:9443** (accepter le certificat auto-signé).

### Portainer Agent (DMZ — 10.0.1.10)

```bash
mkdir ~/portainer-agent && cd ~/portainer-agent
```

```yaml
services:
  agent:
    image: portainer/agent:latest
    container_name: portainer-agent
    restart: unless-stopped
    ports:
      - "9001:9001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /var/lib/docker/volumes:/var/lib/docker/volumes
```

```bash
sudo docker compose up -d
```

### Ajouter l'environnement DMZ dans Portainer

1. Ouvrir **https://10.0.2.10:9443**
2. **Environments > Add environment**
3. Choisir **Docker Standalone**
4. Remplir :
   - Name : `DMZ`
   - Docker API URL : `10.0.1.10:9001`
5. Cliquer **Connect**

Les deux environnements (**local** et **DMZ**) sont alors visibles dans Portainer.

---

## 6. DNS local et reverse proxy — Noms de domaine internes

Les URLs suivantes fonctionnent sans achat de domaine, uniquement sur le réseau privé :

| URL                       | Accessible depuis     | Destination                 |
| ------------------------- | --------------------- | --------------------------- |
| `nutrilab.ynov`           | PC hôte + VM employé  | Site public (10.0.1.10:80)  |
| `admin.nutrilab.ynov`     | VM employé uniquement | Site admin (10.0.2.10:8080) |
| `portainer.nutrilab.ynov` | VM employé uniquement | Portainer (10.0.2.10:9000)  |

### pfSense — DNS Resolver (Host Overrides)

**Services > DNS Resolver > Host Overrides > Add** — créer 3 entrées :

| Hostname    | Domain          | IP          |
| ----------- | --------------- | ----------- |
| `nutrilab`  | `ynov`          | `10.0.1.10` |
| `admin`     | `nutrilab.ynov` | `10.0.2.10` |
| `portainer` | `nutrilab.ynov` | `10.0.2.10` |

**Save** puis **Apply Changes**.

### Backend — Activer HTTP sur Portainer

Modifier `~/portainer/docker-compose.yml` pour exposer le port HTTP 9000 :

```yaml
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: unless-stopped
    command: --http-enabled
    ports:
      - "9443:9443"
      - "9000:9000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
```

```bash
cd ~/portainer
sudo docker compose up -d --force-recreate
```

### Backend — Nginx reverse proxy

```bash
mkdir ~/nginx-proxy && cd ~/nginx-proxy
```

Créer `nginx.conf` :

```nginx
server {
    listen 80;
    server_name admin.nutrilab.ynov;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

server {
    listen 80;
    server_name portainer.nutrilab.ynov;

    location / {
        proxy_pass http://localhost:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Créer `docker-compose.yml` :

```yaml
services:
  nginx-proxy:
    image: nginx:alpine
    container_name: nginx-proxy
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
```

> `network_mode: host` permet à nginx d'atteindre `localhost:8080` et `localhost:9000` directement sur la machine hôte.

```bash
sudo docker compose up -d
```

### PC hôte Linux — `/etc/hosts`

```bash
sudo nano /etc/hosts
```

Ajouter :

```
172.20.10.2   nutrilab.ynov
```

---

## 7. Load Balancing — API

### Principe

Le load balancing consiste à répartir les requêtes entrantes sur plusieurs instances d'un même service. Ici, nginx joue le rôle de **load balancer** devant deux containers API identiques.

```
Client (nginx site public ou admin)
  └── http://10.0.2.10:3000
        └── nginx load balancer
              ├── → api1 (localhost:3001)  ← requête 1
              ├── → api2 (localhost:3002)  ← requête 2
              ├── → api1                  ← requête 3
              └── ...  (round-robin)
```

nginx distribue les requêtes en **round-robin** : une requête sur deux va sur chaque instance. Si une instance tombe, nginx continue d'envoyer les requêtes à l'autre — c'est de la **tolérance aux pannes basique**.

Le reste de l'infra (site public, admin) continue d'appeler `10.0.2.10:3000` sans rien savoir — le load balancer est totalement transparent.

### docker-compose.yml — nutrilab-api

```yaml
services:
  api1:
    image: ghcr.io/tdreser/nutrilab-api:latest
    container_name: nutrilab-api-1
    restart: unless-stopped
    ports:
      - "3001:3000"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      PORT: 3000
      DB_HOST: host.docker.internal
      DB_PORT: 3306
      DB_USER: nutrilab
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: nutrilab
      ALLOWED_ORIGINS: ${ALLOWED_ORIGINS:-}

  api2:
    image: ghcr.io/tdreser/nutrilab-api:latest
    container_name: nutrilab-api-2
    restart: unless-stopped
    ports:
      - "3002:3000"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      PORT: 3000
      DB_HOST: host.docker.internal
      DB_PORT: 3306
      DB_USER: nutrilab
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: nutrilab
      ALLOWED_ORIGINS: ${ALLOWED_ORIGINS:-}

  watchtower:
    image: containrrr/watchtower
    container_name: nutrilab-api-watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /root/.docker/config.json:/config.json:ro
    command: --interval 30 nutrilab-api-1 nutrilab-api-2
```

### nginx-proxy — upstream API

Ajout dans `~/nginx-proxy/nginx.conf` :

```nginx
upstream api_backend {
    server localhost:3001;
    server localhost:3002;
}

server {
    listen 3000;

    location / {
        proxy_pass http://api_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
cd ~/nginx-proxy
sudo docker compose restart
```

---

## 8. HTTPS — Certificats auto-signés

Tous les services sont accessibles en HTTPS avec des certificats auto-signés (openssl). Le navigateur affiche une alerte "Non sécurisé" à accepter une fois — c'est normal en environnement local sans CA reconnue.

Le trafic HTTP redirige automatiquement vers HTTPS sur tous les services.

### Principe

```
Client HTTP  → nginx (port 80)  → redirect 301 → HTTPS
Client HTTPS → nginx (port 443) → SSL termination → service interne
```

### DMZ (10.0.1.10) — nutrilab.ynov

**Génération du certificat :**

```bash
mkdir ~/nutrilab-site/certs && cd ~/nutrilab-site/certs

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nutrilab.key \
  -out nutrilab.crt \
  -subj "/CN=nutrilab.ynov" \
  -addext "subjectAltName=DNS:nutrilab.ynov"
```

**`~/nutrilab-site/nginx-ssl.conf` :**

```nginx
server {
    listen 80;
    server_name nutrilab.ynov;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name nutrilab.ynov;

    ssl_certificate     /etc/nginx/certs/nutrilab.crt;
    ssl_certificate_key /etc/nginx/certs/nutrilab.key;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Le site container passe sur le port `8080` (interne), nginx-ssl prend les ports `80` et `443`.

**`~/nutrilab-site/docker-compose.yml` mis à jour :**

```yaml
services:
  site:
    image: ghcr.io/tdreser/nutrilab-site:latest
    container_name: nutrilab-site
    restart: unless-stopped
    ports:
      - "8080:80"

  nginx-ssl:
    image: nginx:alpine
    container_name: nutrilab-ssl
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./nginx-ssl.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certs:/etc/nginx/certs:ro

  watchtower:
    image: containrrr/watchtower
    container_name: nutrilab-site-watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /root/.docker/config.json:/config.json:ro
    command: --interval 30 nutrilab-site
```

```bash
cd ~/nutrilab-site
sudo docker compose down
sudo docker compose up -d
```

### Backend (10.0.2.10) — admin.nutrilab.ynov + portainer.nutrilab.ynov

**Génération du certificat (couvre les deux domaines) :**

```bash
mkdir ~/nginx-proxy/certs && cd ~/nginx-proxy/certs

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout backend.key \
  -out backend.crt \
  -subj "/CN=admin.nutrilab.ynov" \
  -addext "subjectAltName=DNS:admin.nutrilab.ynov,DNS:portainer.nutrilab.ynov"
```

**`~/nginx-proxy/nginx.conf` complet :**

```nginx
upstream api_backend {
    server localhost:3001;
    server localhost:3002;
}

server {
    listen 3000;
    location / {
        proxy_pass http://api_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

server {
    listen 80;
    server_name admin.nutrilab.ynov portainer.nutrilab.ynov;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name admin.nutrilab.ynov;

    ssl_certificate     /etc/nginx/certs/backend.crt;
    ssl_certificate_key /etc/nginx/certs/backend.key;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

server {
    listen 443 ssl;
    server_name portainer.nutrilab.ynov;

    ssl_certificate     /etc/nginx/certs/backend.crt;
    ssl_certificate_key /etc/nginx/certs/backend.key;

    location / {
        proxy_pass http://localhost:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

**`~/nginx-proxy/docker-compose.yml` :**

```yaml
services:
  nginx-proxy:
    image: nginx:alpine
    container_name: nginx-proxy
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certs:/etc/nginx/certs:ro
```

```bash
cd ~/nginx-proxy
sudo docker compose down
sudo docker compose up -d
```

### pfSense — NAT port 443

**Firewall > NAT > Port Forward > Add** :

| Champ                | Valeur               |
| -------------------- | -------------------- |
| Interface            | WAN                  |
| Protocol             | TCP                  |
| Destination port     | HTTPS (443)          |
| Redirect target IP   | `10.0.1.10`          |
| Redirect target port | HTTPS (443)          |
| NAT Reflection       | Enable (NAT + Proxy) |

---

## 9. Fail2Ban — Protection contre les attaques par force brute

Fail2Ban surveille les logs et bannit automatiquement les IPs qui montrent des comportements suspects (trop de tentatives échouées). Installé sur la DMZ et le Backend.

### Principe

```
Tentatives SSH ou HTTP répétées
  └── Fail2Ban lit les logs
        └── > 5 tentatives en 10 min → ban IP pendant 1h via iptables
```

### Installation (DMZ et Backend)

```bash
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
```

### Exposer les logs nginx depuis Docker

Fail2Ban lit les logs sur le filesystem host. Il faut monter le dossier de logs nginx depuis le container.

**DMZ** — ajouter dans `~/nutrilab-site/docker-compose.yml` :

```yaml
services:
  vitrine:
    ...
    volumes:
      - ./logs:/var/log/nginx
```

**Backend** — ajouter dans `~/nginx-proxy/docker-compose.yml` :

```yaml
services:
  nginx-proxy:
    ...
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certs:/etc/nginx/certs:ro
      - ./logs:/var/log/nginx
```

```bash
sudo docker rm -f <container>
sudo docker compose up -d
```

### Configuration `/etc/fail2ban/jail.local`

**DMZ** :

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
banaction = iptables-multiport

[sshd]
enabled = true
port    = ssh
logpath = /var/log/auth.log

[nginx-http-auth]
enabled  = true
port     = http,https
logpath  = /home/admin/nutrilab-site/logs/error.log
```

**Backend** (même config, chemin différent) :

```ini
[nginx-http-auth]
enabled  = true
port     = http,https
logpath  = /home/admin/nginx-proxy/logs/error.log
```

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo fail2ban-client status nginx-http-auth
```

---

## 10. CI/CD — GitHub Actions

Chaque repo possède un workflow `.github/workflows/deploy.yml` qui :

1. Se déclenche sur chaque push sur `main`
2. Build l'image Docker
3. La pousse sur GHCR (`ghcr.io/tdreser/<nom>:latest`)

Watchtower vérifie toutes les 30 secondes si une nouvelle image est disponible et redémarre le container automatiquement.

> Rendre le package GHCR **public** pour éviter d'avoir à s'authentifier sur les VMs.

---

## 11. Structure des repos

### Nutrilab-Api

```
Nutrilab-Api/
├── server.js               # Point d'entrée Express
├── package.json
├── Dockerfile
├── docker-compose.yml
├── .env.example
└── src/
    ├── db/
    │   └── database.js     # Pool MySQL + initDB()
    ├── routes/
    │   └── products.js     # Routes /products
    └── controllers/
        └── productsController.js  # CRUD complet
```

**Endpoints API :**

| Méthode | Route         | Description             |
| ------- | ------------- | ----------------------- |
| GET     | /products     | Liste tous les produits |
| GET     | /products/:id | Détail d'un produit     |
| POST    | /products     | Créer un produit        |
| PUT     | /products/:id | Modifier un produit     |
| DELETE  | /products/:id | Supprimer un produit    |
| DELETE  | /products     | Vider le catalogue      |
| GET     | /health       | Vérification état API   |

### Nutrilab-site-public / Nutrilab-cote-admin

Sites statiques (HTML/CSS/JS vanilla) servis par Nginx Alpine.

Le `nginx.conf` de chaque container proxyfie `/api/` vers l'API backend :

```nginx
location /api/ {
    proxy_pass http://10.0.2.10:3000/;
}
```

Ainsi le JS appelle simplement `/api/products` — le proxy gère le routage vers le bon backend.

---

## 12. Flux de données

```
Navigateur (WAN / PC hôte)
  └── pfSense NAT :80/:443 ──► VM DMZ 10.0.1.10
                                    ├── :443  nginx-ssl (HTTPS → redirect)
                                    │           └── proxy → localhost:8080
                                    └── :8080 container nutrilab-site (nginx)
                                                  ├── /       → HTML/JS statique
                                                  └── /api/   → proxy → 10.0.2.10:3000

Employé (LAN 192.168.10.x) — après auth portail captif
  ├── nutrilab.ynov      → pfSense DNS → 10.0.1.10 (même chemin que ci-dessus)
  ├── admin.nutrilab.ynov    → 10.0.2.10:443 (nginx-proxy HTTPS)
  │                                └── proxy → localhost:8080 (container admin)
  └── portainer.nutrilab.ynov → 10.0.2.10:443 (nginx-proxy HTTPS)
                                       └── proxy → localhost:9000 (Portainer HTTP)

VM Backend 10.0.2.10
  ├── :443   nginx-proxy  (HTTPS — admin + portainer)
  ├── :8080  container admin      (nginx)
  ├── :3000  nginx load balancer  → :3001 api1, :3002 api2
  ├── :9000  container Portainer  (HTTP interne)
  ├── :9443  container Portainer  (HTTPS direct)
  └── :3306  MySQL (hôte natif)

VM DMZ 10.0.1.10
  └── :9001  container Portainer Agent
```
