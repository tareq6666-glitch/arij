# Reconnaissance faciale — Création de compte

L’inscription sur le site utilise une **vérification du visage** (détection faciale) avant d’autoriser l’envoi du formulaire. C’est fait côté navigateur avec la librairie **face-api.js**.

## Ce que vous devez savoir

- **Par défaut** : les modèles de détection sont chargés depuis un CDN (jsDelivr). Aucun fichier à télécharger depuis GitHub pour faire fonctionner l’app.
- **Optionnel** : si vous préférez héberger les modèles vous-même (réseau local, pas de CDN, etc.), vous pouvez télécharger les **weights** depuis le dépôt GitHub et les servir depuis votre projet.

---

## Option 1 : Utiliser le CDN (par défaut)

Rien à faire. L’application charge les modèles depuis :

- `https://cdn.jsdelivr.net/gh/justadudewhohacks/face-api.js@master/weights`

Cela utilise le dossier **weights** du dépôt **face-api.js** sur GitHub.

---

## Option 2 : Héberger les modèles localement (depuis GitHub)

Si vous voulez que les modèles soient servis par votre site (dossier `public`), procédez ainsi.

### 1. Dépôt GitHub à utiliser

- **Dépôt** : [justadudewhohacks/face-api.js](https://github.com/justadudewhohacks/face-api.js)
- **Ce qu’il faut récupérer** : uniquement le contenu du dossier **weights** (fichiers de modèles pré-entraînés).

Lien direct vers le dossier :  
[https://github.com/justadudewhohacks/face-api.js/tree/master/weights](https://github.com/justadudewhohacks/face-api.js/tree/master/weights)

### 2. Fichiers à télécharger

Pour la **détection de visage** (étape d’inscription), un seul modèle est nécessaire :

- `tiny_face_detector_model-weights_manifest.json`
- `tiny_face_detector_model-shard1`

Vous pouvez soit :

- **Télécharger tout le dossier `weights`** (tous les modèles),  
  soit  
- **Ne télécharger que ces deux fichiers** pour le tiny face detector.

### 3. Où les placer dans le projet

1. Créez le dossier **`public/models`** à la racine du projet (à côté de `src`, `server`, etc.).
2. Copiez-y le contenu du dossier **weights** (ou au minimum les deux fichiers ci-dessus).
3. La structure doit être par exemple :
   - `public/models/tiny_face_detector_model-weights_manifest.json`
   - `public/models/tiny_face_detector_model-shard1`

### 4. Utiliser ces modèles dans l’app

Définissez la variable d’environnement pour que le composant charge les modèles depuis `/models` au lieu du CDN :

- Dans un fichier **`.env`** à la racine du projet (frontend Vite) :
  ```env
  VITE_FACE_MODELS_URL=/models
  ```
- Redémarrez le serveur de dev (`npm run dev`). Les modèles seront chargés depuis `https://votre-origine/models`, donc depuis `public/models`.

---

## Résumé : quoi “envoyer” ou récupérer de GitHub

| Besoin | Action |
|--------|--------|
| Faire tourner l’app sans rien télécharger | Rien : le CDN est utilisé par défaut. |
| Héberger les modèles vous-même | Aller sur [face-api.js/weights](https://github.com/justadudewhohacks/face-api.js/tree/master/weights), télécharger au minimum `tiny_face_detector_model-weights_manifest.json` et `tiny_face_detector_model-shard1`, les mettre dans `public/models`, et définir `VITE_FACE_MODELS_URL=/models`. |

---

## Flux d’inscription

1. L’utilisateur remplit le formulaire (nom, prénom, email, etc.).
2. Il clique sur **« Lancer la vérification du visage »**.
3. La caméra s’affiche ; les modèles sont chargés (CDN ou `/models`).
4. Dès qu’un visage est détecté, le bouton **« Valider et continuer »** apparaît.
5. Après validation, l’étape faciale est considérée comme réussie.
6. L’utilisateur peut alors envoyer le formulaire (CAPTCHA + bouton « S’inscrire »).

Si la caméra est refusée ou les modèles ne se chargent pas, un message d’erreur s’affiche et l’utilisateur peut annuler ou réessayer.
