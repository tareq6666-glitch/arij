# Comment le site Bio Bee est relié à PostgreSQL

## Chaîne de liaison

```
[Site React]  →  [Backend Express]  →  [PostgreSQL]
     │                    │                    │
  (navigateur)       (Node.js sur             (base
  localhost:5173     localhost:3001)          bio_bee)
```

1. **Le site (frontend)** : React tourne avec Vite (par ex. `http://localhost:5173`).
2. **Les requêtes API** : Inscription et connexion envoient des requêtes vers `/api/register` et `/api/login`.
3. **Le proxy Vite** : En développement, Vite redirige tout ce qui commence par `/api` vers le backend (`http://localhost:3001`).
4. **Le backend (server)** : Express reçoit les requêtes, lit/écrit en base via `pg` (node-postgres).
5. **PostgreSQL** : Les utilisateurs sont enregistrés dans la base `bio_bee`, table `users`.

---

## Étapes pour que tout soit relié

### 1. Fichier `.env` dans `server/`

Le backend doit avoir un fichier **`server/.env`** (pas seulement `.env.example`) avec la connexion PostgreSQL :

```
DATABASE_URL=postgresql://postgres:VOTRE_MOT_DE_PASSE@localhost:5432/bio_bee
PORT=3001
```

Remplacez `VOTRE_MOT_DE_PASSE` par le mot de passe de votre utilisateur PostgreSQL. L’utilisateur par défaut est `postgres`.

### 2. Créer la base et les tables

La base `bio_bee` doit exister dans PostgreSQL (pgAdmin ou `createdb bio_bee`). Puis initialiser la table `users` :

```bash
cd server
npm install
npm run db:init
```

### 3. Lancer le backend (connexion à PostgreSQL)

```bash
cd server
npm run dev
```

Vous devez voir :
- `PostgreSQL connecté (base bio_bee)`
- `Serveur API sur http://localhost:3001`

Si vous voyez une erreur PostgreSQL, vérifiez `DATABASE_URL` dans `.env` et que PostgreSQL est démarré.

### 4. Lancer le site (frontend)

Dans un second terminal, à la **racine** du projet :

```bash
npm run dev
```

Ouvrez le site (par ex. `http://localhost:5173`).

### 5. Tester la liaison

- **Inscription** : Allez sur « S'inscrire », remplissez le formulaire et validez.  
  → La requête part vers le backend, qui enregistre l’utilisateur dans PostgreSQL.
- **Connexion** : Utilisez le même e-mail et mot de passe.  
  → Le backend vérifie en base et renvoie les infos utilisateur.

Pour vérifier les données : pgAdmin → base **bio_bee** → Tables → **users**.

### 6. (Optionnel) Créer un compte admin

```bash
cd server
node scripts/createAdmin.js
```

Cela crée (ou met à jour) un utilisateur admin (par défaut `admin@bio.tn` / `BioBee2026`).

---

## Résumé

| Élément        | Rôle |
|----------------|------|
| **PostgreSQL** | Base `bio_bee`, table `users`. |
| **server/.env** | Contient `DATABASE_URL` pour la connexion. |
| **Backend (server)** | Reçoit les appels `/api/*`, se connecte à PostgreSQL via `pg`. |
| **Frontend** | Envoie inscription / connexion vers `/api/register` et `/api/login`. |
| **Proxy Vite** | En dev, redirige `/api` vers `http://localhost:3001`. |

Le mot de passe PostgreSQL ne doit jamais figurer dans le code source. Gardez-le uniquement dans `.env` (déjà dans `.gitignore`).
