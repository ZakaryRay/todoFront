# 📝 Todo List

Une application de gestion de tâches (todo list) construite avec **React** (front-end), **Laravel** (back-end / API) et **PostgreSQL** (base de données).

## 📚 Table des matières

- [Stack technique](#-stack-technique)
- [Fonctionnalités](#-fonctionnalités)
- [Prérequis](#️-prérequis)
- [Installation](#️-installation)
  - [1. Cloner le projet](#1-cloner-le-projet)
  - [2. Configuration du back-end (Laravel)](#2-configuration-du-back-end-laravel)
  - [3. Configuration du front-end (React)](#3-configuration-du-front-end-react)
- [Structure du projet](#-structure-du-projet)
- [Endpoints de l'API](#-endpoints-de-lapi)
- [Modèle de données](#️-modèle-de-données)
- [Licence](#-licence)
- [Auteur](#️-auteur)

## 🚀 Stack technique

- **Front-end** : React
- **Back-end** : Laravel (PHP)
- **Base de données** : PostgreSQL
- **API** : REST (Laravel)

## 📋 Fonctionnalités

- Créer une nouvelle tâche
- Afficher la liste des tâches
- Marquer une tâche comme complétée
- Modifier une tâche
- Supprimer une tâche

## 🛠️ Prérequis

- PHP >= 8.2
- Composer
- Node.js >= 18 et npm (ou yarn)
- PostgreSQL (local ou hébergé, ex. Neon, Supabase)

## ⚙️ Installation

### 1. Cloner le projet

```bash
git clone https://github.com/votre-utilisateur/todo-list.git
cd todo-list
```

### 2. Configuration du back-end (Laravel)

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```

Configurer la connexion à la base de données dans le fichier `.env` :

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=todo_list
DB_USERNAME=postgres
DB_PASSWORD=votre_mot_de_passe
```

Lancer les migrations :

```bash
php artisan migrate
```

Démarrer le serveur Laravel :

```bash
php artisan serve
```

L'API sera disponible sur `http://127.0.0.1:8000`.

### 3. Configuration du front-end (React)

```bash
cd ../frontend
npm install
```

Créer un fichier `.env` à la racine du front-end pour pointer vers l'API :

```env
REACT_APP_API_URL=http://127.0.0.1:8000/api
```

Démarrer l'application React :

```bash
npm start
```

L'application sera disponible sur `http://localhost:3000`.

## 📂 Structure du projet

```
todo-list/
├── backend/          # API Laravel
│   ├── app/
│   ├── routes/
│   └── ...
├── frontend/          # Application React
│   ├── src/
│   ├── public/
│   └── ...
└── README.md
```

## 🔌 Endpoints de l'API

| Méthode | Route              | Description                  |
|---------|---------------------|-------------------------------|
| GET     | `/api/tasks`         | Récupérer toutes les tâches   |
| POST    | `/api/tasks`         | Créer une nouvelle tâche      |
| GET     | `/api/tasks/{id}`    | Récupérer une tâche spécifique|
| PUT     | `/api/tasks/{id}`    | Modifier une tâche            |
| DELETE  | `/api/tasks/{id}`    | Supprimer une tâche           |

## 🗄️ Modèle de données

Table `tasks` :

| Colonne      | Type       | Description                  |
|--------------|-----------|-------------------------------|
| id           | integer    | Identifiant unique             |
| title        | string     | Titre de la tâche              |
| description  | text       | Description (optionnelle)      |
| completed    | boolean    | Statut de la tâche             |
| created_at   | timestamp  | Date de création                |
| updated_at   | timestamp  | Date de dernière modification  |

## 📄 Licence

Ce projet est sous licence MIT.

## ✍️ Auteur

Votre nom
