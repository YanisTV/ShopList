# 🛒 ShopList

**Application web mobile first pour préparer et passer ses courses : catalogue, recettes, listes toutes prêtes, panier et carte des magasins.**

Projet réalisé en binôme en méthode agile, avec un back-end PHP / MySQL et une API REST en JSON.

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)

---

## 📸 Aperçu

| Accueil | Boutique | Panier |
|---|---|---|
| ![Accueil](docs/screenshots/accueil.png) | ![Boutique](docs/screenshots/boutique.png) | ![Panier](docs/screenshots/panier.png) |

---

## ✨ Fonctionnalités

- **Catalogue de produits** avec filtres par catégorie et recherche
- **Recettes** : on consulte une recette et on ajoute tous ses ingrédients au panier en un clic
- **Listes toutes prêtes** à ajouter directement au panier
- **Panier** avec calcul du total, sauvegardé en base pour les utilisateurs connectés
- **Commande** enregistrée en base dans une transaction SQL (la commande et ses lignes sont créées ensemble ou pas du tout)
- **Partage du panier** sur les réseaux
- **Carte des magasins** avec Leaflet
- **Inscription / connexion** avec sessions PHP
- Interface **mobile first**, adaptée ensuite au desktop

---

## 🛠️ Stack technique

| Côté | Technologies |
|---|---|
| Front-end | HTML sémantique, CSS (mobile first, media queries), JavaScript (DOM, `fetch`) |
| Back-end | PHP, PDO, API REST en JSON |
| Base de données | MySQL (11 tables) |
| Carte | Leaflet |
| Outils | Git, GitHub Projects, VS Code |

---

## 🏗️ Architecture

```
ShopList/
├── index.php            # page d'accueil
├── pages/               # pages du site (boutique, connexion, inscription, magasins…)
├── components/          # header et footer réutilisables
├── api/                 # API REST (JSON) appelée en fetch par le front
│   ├── auth/            # inscription, connexion, déconnexion, vérification de session
│   ├── products/        # catalogue
│   ├── recipes/         # recettes et ingrédients
│   ├── lists/           # listes toutes prêtes
│   ├── stores/          # magasins (pour la carte)
│   ├── orders/          # validation de commande
│   └── config.php       # connexion PDO et fonctions utilitaires
├── assets/              # CSS, JS, images
└── shoplist_db.sql      # script de création de la base
```

Le front ne parle jamais directement à la base : chaque page charge ses données via `fetch` sur l'API, qui renvoie du JSON.

**Base de données** : `users`, `products`, `categories`, `product_prices`, `stores`, `recipes`, `recipe_ingredients`, `shopping_lists`, `shopping_list_items`, `orders`, `order_items`.

---

## 🔒 Sécurité

- **Requêtes préparées PDO** partout, avec l'émulation désactivée : protection contre les injections SQL
- **Mots de passe hachés** avec bcrypt (`password_hash` / `password_verify`)
- **Validation des entrées** côté serveur (email, champs obligatoires)
- **Identifiants de la base hors du dépôt** : le fichier de configuration est exclu par `.gitignore`
- Messages d'erreur génériques : la réponse ne révèle aucun détail technique

---

## 🚀 Lancer le projet en local

**Prérequis** : PHP 8+ et MySQL (XAMPP, WAMP ou MAMP conviennent).

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/YanisTV/ShopList.git
   cd ShopList
   ```

2. **Créer la base** en important `shoplist_db.sql` (via phpMyAdmin ou en ligne de commande) :
   ```bash
   mysql -u root -p < shoplist_db.sql
   ```

3. **Créer le fichier de configuration** `api/config/param.dev.php` (il n'est pas versionné) :
   ```php
   <?php
   define('DB_HOST', 'localhost');
   define('DB_NAME', 'shoplist_db');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_CHARSET', 'utf8mb4');
   ```

4. **Lancer le serveur**
   ```bash
   php -S localhost:8000
   ```
   puis ouvrir http://localhost:8000

---

## 🤝 Organisation du projet

- **Méthode agile**, suivi des tâches dans **GitHub Projects** (To do / In progress / Done)
- **Une branche par fonctionnalité**, jamais de commit direct sur `main`
- **Pull requests relues** avant chaque merge
- Mises en production fréquentes d'une version stable

---

## 👥 Auteurs

- **Yanis Amand** · [@YanisTV](https://github.com/YanisTV)
- **PRÉNOM NOM** · [@pseudo-du-binome](https://github.com/pseudo-du-binome)
