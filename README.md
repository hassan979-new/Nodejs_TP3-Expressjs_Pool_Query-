# Node.js – TP Express avec PostgreSQL et EJS

## 📖 Description
Ce projet est une **application Node.js** utilisant **Express.js**, **PostgreSQL** et le moteur de templates **EJS** pour gérer une liste d’utilisateurs.  
Il illustre la mise en place d’un CRUD complet (Create, Read, Update, Delete) avec validation des données, stylisation moderne et gestion des erreurs.

---

## 📂 Structure du projet
```
mon-projet-express/
├── config/
│   └── db.js
├── public/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
├── routes/
│   └── index.js
├── views/
│   ├── partials/
│   │   ├── header.ejs
│   │   └── footer.ejs
│   └── pages/
│       └── home.ejs
├── .env
├── app.js
└── package.json
```

---

## ⚙️ Fonctionnalités

### Base de données PostgreSQL
- Connexion via **pg.Pool** configurée avec les variables d’environnement.  
- Table `utilisateurs` contenant `id`, `nom`, `prenom`, `email`.  
- Requêtes SQL pour lecture, insertion, mise à jour et suppression.  

### Middleware de validation
- Utilisation de **express-validator** pour contrôler les champs `nom` et `email`.  
- Gestion des erreurs avec affichage dans la vue EJS.  

### Interface utilisateur
- Formulaire pour ajouter un utilisateur.  
- Liste des utilisateurs avec possibilité d’édition et de suppression.  
- Stylisation moderne avec **CSS responsive**.  

### Routes principales
- `GET /users` : affiche la liste des utilisateurs.  
- `POST /users` : ajoute un nouvel utilisateur avec validation.  
- `POST /users/:id/edit` : modifie un utilisateur existant.  
- `POST /users/:id/delete` : supprime un utilisateur.  

### Gestion des erreurs
- Affichage des erreurs de validation dans la vue.  
- Page 404 personnalisée avec message clair.  
- Gestion des erreurs serveur avec rendu EJS.  

---

## 🖥️ Exemple d’exécution

https://github.com/user-attachments/assets/6adff2c4-502b-483e-8bb9-1ffb7bbfa963

---

## 💡 Concepts pratiqués
- Connexion à une base PostgreSQL avec **pg**.  
- Utilisation des **middlewares** dans Express.  
- Validation des données avec **express-validator**.  
- Templates dynamiques avec **EJS**.  
- Stylisation responsive avec **CSS moderne**.  
- Architecture MVC simplifiée (routes, vues, config).  

---

## 🧑‍💻 Auteur
- 👤 **Agouram Hassan**  
- ⚙️ Développement Node.js
- 🎓 Instructor : **Mr. LACHGAR**  
- 📅 Mai 2026

