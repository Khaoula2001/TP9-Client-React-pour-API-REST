# TP 9 — Client React pour API REST (Compte rendu)

Ce document résume, étape par étape, la réalisation d’un client React qui consomme une API REST « Comptes ».
Il inclut les commandes utilisées, les extraits de code principaux, ainsi que les captures d’écran et la vidéo de démonstration.

---

## 0) Pré‑requis — Installation de Node.js, npm et Create React App

- Télécharger Node.js (version LTS recommandée) : https://nodejs.org/
- Vérifier les versions installées :

```bash
node -v
npm -v
```

Capture de validation des versions Node/npm :

![Node et npm installés](./screens/2025-10-30_23h46_54.png)

Installation de l’outil `create-react-app` (optionnel, `npx` suffit) :

```bash
npm install -g create-react-app
```

![Installation de create-react-app](./screens/2025-10-30_23h48_12.png)

---

## 1) Initialisation du projet React

Création du projet et entrée dans le dossier :

```bash
npx create-react-app compte-client
cd compte-client
```

![Création du projet et scripts disponibles](./screens/2025-10-30_23h52_21.png)

Installation de Bootstrap :

```bash
npm install bootstrap
```

![Installation de Bootstrap](./screens/2025-10-30_23h52_26.png)

Ajouter Bootstrap dans `src/index.js` :

```javascript
// src/index.js
import 'bootstrap/dist/css/bootstrap.min.css';
```

---

## 2) Configuration du endpoint API

Créer le fichier `src/config.js` pour centraliser l’URL de l’API :

```javascript
// src/config.js
const API_BASE_URL = "http://localhost:8082/api";
export default API_BASE_URL;
```

- `API_BASE_URL` correspond à l’URL de base du backend REST (adapter selon l’environnement).

---

## 3) Composant de liste — `CompteList`

Créer `src/components/CompteList.js` :

Voir le code complet dans `compte-client/src/components/CompteList.js`. Extrait minimal :

```javascript
// GET ${API_BASE_URL}/comptes puis affichage dans un tableau
useEffect(() => {
  axios.get(`${API_BASE_URL}/comptes`).then(r => setComptes(r.data));
}, []);
```

Points clés :
- `useEffect` déclenche un GET au montage du composant.
- Utiliser des backticks (`` ` ``) pour `${API_BASE_URL}` dans l’URL.

---

## 4) Composant formulaire — `CompteForm`

Créer `src/components/CompteForm.js` :

Voir le code complet dans `compte-client/src/components/CompteForm.js`. Extrait minimal :

```javascript
// Soumission du formulaire vers ${API_BASE_URL}/comptes
const handleSubmit = (e) => {
  e.preventDefault();
  axios.post(`${API_BASE_URL}/comptes`, compte).then(() => alert('Compte ajouté'));
};
```

Points clés :
- `handleChange` met à jour l’état local champ par champ.
- `handleSubmit` envoie un POST vers l’API et affiche une confirmation.

Aperçu (IDE + serveur de dév) :

![Code et compilation ok](./screens/2025-10-31_00h00_32.png)

---

## 5) Intégration dans l’application — `App.js`

Brancher les deux composants dans l’app :

Voir le code complet dans `compte-client/src/App.js`. Extrait minimal :

```javascript
// Composition des composants
export default function App() {
  return (<>
    <CompteForm />
    <CompteList />
  </>);
}
```

Organisation : le formulaire en haut, la liste en dessous.

---

## 6) Lancer et tester l’application

Depuis le dossier `compte-client` :

```bash
npm start
```

Application accessible sur http://localhost:3000.

Capture d’exécution et de compilation Webpack :

![Serveur de développement et app en cours d’exécution](./screens/2025-10-31_00h29_09.png)

---

## Vidéo de démonstration

- Vidéo de démonstration du fonctionnement de l’application :

<video src="./screens/2025-10-31_00h56_37.mp4" controls width="720" poster="./screens/2025-10-31_00h29_09.png">
  Votre navigateur ne supporte pas l’élément vidéo. Téléchargez la vidéo ici :
  <a href="./screens/2025-10-31_00h56_37.mp4">./screens/2025-10-31_00h56_37.mp4</a>
</video>

---

## Structure du dépôt (extrait)

```
TP9-Client-React-pour-API-REST/
├─ README.md              ← ce document
├─ compte-client/         ← projet React
└─ screens/               ← captures d’écran et vidéo
```

