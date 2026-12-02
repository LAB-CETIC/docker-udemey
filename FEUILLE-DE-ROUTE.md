# Feuille de route : Projet 1, Docker (student-list / POZOS)

> Source : [README.md](README.md), l'énoncé officiel, traduit et découpé en étapes.
> Barème : **20 points** = Build & test (7) + Infrastructure as Code (5) + Registry (4) + Rendu (4).
> Coche chaque case `[x]` au fur et à mesure.

---

## Contexte

**POZOS** est une entreprise française qui développe des logiciels pour les lycées.
Son application `student_list` tourne aujourd'hui sur un seul serveur, sans scalabilité ni haute disponibilité, et chaque mise en production pose problème.
Ta mission : construire un **POC** qui montre comment Docker rend l'infrastructure découplée, facile à déployer et automatisée.

**L'application a 2 modules :**

| Module | Techno | Rôle |
|---|---|---|
| API REST | Python / Flask | Renvoie la liste des étudiants (fichier JSON). Authentification basique obligatoire. |
| Web app | HTML + PHP | Page où l'utilisateur affiche la liste des étudiants en appelant l'API. |

**Objectif :** un conteneur par module, et les deux doivent communiquer.

**Contraintes :**
- Une seule machine avec Docker, où se font le build et le déploiement.
- Ne désactive **ni le pare-feu ni aucun mécanisme de sécurité**. Si tu y es obligé, justifie-le dans le rendu.

**Fichiers du projet :**

| Fichier | Rôle | À faire |
|---|---|---|
| `simple_api/Dockerfile` | Construit l'image de l'API | ✍️ **À écrire** (vide) |
| `docker-compose.yaml` | Lance l'API et la web app | ✍️ **À écrire** (vide) |
| `simple_api/requirements.txt` | Paquets Python de l'API | Ne pas toucher |
| `simple_api/student_age.json` | Liste des étudiants et de leur âge | Ne pas toucher |
| `simple_api/student_age.py` | Code de l'API | À lire (identifiants, chemins) |
| `website/index.php` | Page utilisateur | ✍️ Modifier la ligne `$url` |

---

## Étape 1 : Build & test de l'API (7 pts)

### 1.1 Écrire `simple_api/Dockerfile`

- [ ] **Image de base :** `python:3.13-slim`
- [ ] **Mainteneur :** indiquer les informations du mainteneur
- [ ] **Code source :** copier `student_age.py` à la racine `/` du conteneur
- [ ] **Prérequis système :** installer les paquets nécessaires à Flask/LDAP. L'énoncé donne :
  ```bash
  apt update -y && apt install python-dev python3-dev libsasl2-dev python-dev libldap2-dev libssl-dev -y
  ```
  > 💡 Un des paquets de cette liste n'existe plus dans les images Debian récentes. Si le build échoue, lis bien le message d'erreur.
- [ ] **requirements.txt :** le copier dans `/`, puis lancer `pip3 install -r /requirements.txt`
- [ ] **Volume :** créer le dossier `/data` et le déclarer comme volume (c'est là que sera monté `student_age.json`)
- [ ] **Port :** exposer le port `5000`
- [ ] **Commande de démarrage :**
  ```dockerfile
  CMD [ "python3", "./student_age.py" ]
  ```

### 1.2 Builder et lancer

- [ ] Builder l'image (choisis un nom et un tag)
- [ ] Lancer le conteneur en **montant `student_age.json` sur `/data/student_age.json`**
- [ ] Publier le port **5000**
- [ ] Lire les logs et vérifier que l'API écoute et répond

### 1.3 Tester

- [ ] Lancer :
  ```bash
  curl -u toto:python -X GET http://<IP_hôte>:<port_exposé>/pozos/api/v1.0/get_student_ages
  ```
  > 💡 Sous Windows PowerShell, `curl` est un alias de `Invoke-WebRequest`. Tape **`curl.exe`** pour avoir le vrai curl.
- [ ] 📸 **Capture d'écran** de la réponse JSON

---

## Étape 2 : Infrastructure as Code avec docker-compose (5 pts)

### 2.1 Préparer `website/index.php`

- [ ] Remplacer `<api_ip_or_name:port>` dans la ligne ci-dessous par l'adresse de l'API **vue depuis le conteneur web** :
  ```php
  $url = 'http://<api_ip_or_name:port>/pozos/api/v1.0/get_student_ages';
  ```
  > 💡 Dans un réseau Docker, les conteneurs se trouvent **par leur nom de service**.

### 2.2 Écrire `docker-compose.yaml` avec 2 services

**Service `website` :**
- [ ] image : `php:apache`
- [ ] environnement : `USERNAME` et `PASSWORD` pour s'authentifier auprès de l'API
- [ ] volume : `./website:/var/www/html`
- [ ] dépendance : démarrer **après** l'API
- [ ] port : exposé pour y accéder depuis le navigateur

**Service `api` :**
- [ ] image : celle buildée à l'étape 1
- [ ] volume : `student_age.json` monté dans `/data/student_age.json`
- [ ] port : `5000`
- [ ] réseau : un **réseau dédié** au projet (les deux services dessus)

### 2.3 Déployer et tester

- [ ] Supprimer les conteneurs créés à l'étape 1
- [ ] Lancer la stack avec docker compose
- [ ] Ouvrir le site dans le navigateur et cliquer sur **« List Student »**
- [ ] 📸 **Capture d'écran** de la liste affichée

---

## Étape 3 : Registre Docker privé (4 pts)

- [ ] Déployer un **registre Docker** ([doc](https://docs.docker.com/registry/))
- [ ] Déployer une **interface web** pour le registre ([joxit/docker-registry-ui](https://hub.docker.com/r/joxit/docker-registry-ui/)), *ou* Portus pour les deux
- [ ] Taguer ton image API pour ton registre
- [ ] **Pousser** l'image dans le registre
- [ ] 📸 **Capture d'écran** de l'image visible dans l'interface web

> 💡 Bonne pratique : déployer le registre et son interface avec un fichier compose dédié.

---

## Étape 4 : Rendu (4 pts)

Un **dépôt GitHub à ton nom** contenant :

- [ ] `README.md` avec **explications et captures d'écran** de chaque étape
- [ ] `Dockerfile`
- [ ] `docker-compose.yml`
- [ ] (optionnel) le compose du registre
- [ ] Un dossier propre pour les captures, par exemple `screenshots/`

**Critères de notation :**
- Qualité des explications
- Qualité des captures (pertinentes, lisibles)
- Qualité de la présentation
- Structure du dépôt GitHub

> Le rendu s'envoie à l'adresse indiquée dans [README.md](README.md). En retour, tu reçois le lien de la solution.

---

## Suivi

| Étape | Points | Statut |
|---|---|---|
| 1. Build & test API | 7 | ⬜ |
| 2. docker-compose | 5 | ⬜ |
| 3. Registre privé | 4 | ⬜ |
| 4. Rendu GitHub | 4 | ⬜ |
