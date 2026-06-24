# Guide de déploiement GitHub Pages
## Système de Suivi des Visites - VHP ASSIST

**100% Gratuit - Sans abonnement - Sans carte bancaire**

---

## 📋 Prérequis

- Un compte GitHub (gratuit)
- Git installé (optionnel)

---

## 🚀 Étape 1 : Créer un compte GitHub

1. Allez sur [github.com](https://github.com)
2. Cliquez sur **"Sign up"**
3. Créez votre compte gratuit

---

## 📦 Étape 2 : Créer un nouveau dépôt

1. Cliquez sur le bouton **"+"** en haut à droite
2. Sélectionnez **"New repository"**
3. Nommez le dépôt : `vhp-assist-visits`
4. Cochez **"Public"** (pour GitHub Pages gratuit)
5. Cliquez sur **"Create repository"**

---

## 📤 Étape 3 : Uploader les fichiers

### Option A : Via l'interface web (recommandé)

1. Dans votre dépôt, cliquez sur **"uploading an existing file"**
2. Glissez-déposez tout le dossier `supervisor-visit-tracker`
3. Cliquez sur **"Commit changes"**

### Option B : Via Git (pour les avancés)

```bash
cd supervisor-visit-tracker
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/VOTRE_UTILISATEUR/vhp-assist-visits.git
git push -u origin main
```

---

## 🌐 Étape 4 : Activer GitHub Pages

1. Dans votre dépôt, allez dans **"Settings"**
2. Dans le menu gauche, cliquez sur **"Pages"**
3. Dans **"Source"**, sélectionnez :
   - Branch: `main`
   - Folder: `/ (root)`
4. Cliquez sur **"Save"**

---

## ✅ Étape 5 : Accéder à votre site

Après quelques secondes, votre site sera accessible à :

```
https://VOTRE_UTILISATEUR.github.io/vhp-assist-visits/
```

---

## 👥 Comptes utilisateurs

| Utilisateur | Mot de passe | Rôle |
|------------|--------------|------|
| badr | 1234 | Superviseur |
| mustapha | 1234 | Superviseur |
| reda | 1234 | Superviseur |
| admin | admin123 | Administrateur |

---

## 📱 Fonctionnalités

### Espace Superviseur
- ✅ Ajouter des visites
- ✅ Modifier ses visites
- ✅ Supprimer ses visites
- ✅ Rechercher et filtrer
- ✅ Statistiques personnelles
- ✅ Graphiques

### Espace Administrateur
- ✅ Voir toutes les visites
- ✅ Statistiques globales
- ✅ Graphiques par superviseur
- ✅ Export CSV
- ✅ Filtres avancés

---

## ⚠️ Important : Données locales

Ce site utilise le **localStorage** du navigateur pour stocker les données.

### Avantages
- ✅ 100% gratuit
- ✅ Pas de serveur requis
- ✅ Fonctionne hors ligne
- ✅ Pas de limite de stockage

### Limitations
- ⚠️ Les données sont stockées par navigateur
- ⚠️ Si vous changez d'ordinateur, les données ne suivent pas
- ⚠️ Si vous videz le cache du navigateur, les données seront perdues

### Solution : Sauvegarde manuelle
L'admin peut exporter les données en CSV régulièrement pour les sauvegarder.

---

## 🔧 Personnalisation

### Changer le nom du site
Modifiez le fichier `index.html` :
```html
<h1 class="brand-title">VOTRE NOM</h1>
```

### Changer les couleurs
Modifiez le fichier `css/style.css` :
```css
:root {
    --primary-color: #1a73e8;  /* Changez cette couleur */
}
```

### Ajouter des utilisateurs
Modifiez le fichier `js/firebase-config.js` :
```javascript
const PREDEFINED_USERS = {
    'nouveau': { password: '1234', role: 'supervisor', name: 'Nouveau' },
    // ...
};
```

---

## 🛠️ Dépannage

### Le site ne se charge pas
- Vérifiez que GitHub Pages est activé dans Settings > Pages
- Attendez quelques minutes et réessayez

### Les données ne s'enregistrent pas
- Vérifiez que le localStorage n'est pas bloqué par votre navigateur
- Essayez un autre navigateur

### Erreur 404
- Vérifiez que le fichier `index.html` est à la racine du dépôt

---

## 📞 Support

Pour toute question, créez une issue sur GitHub ou contactez l'équipe VHP ASSIST.

---

**Version :** 1.0.0 (GitHub Pages)  
**Hébergement :** 100% Gratuit  
**Base de données :** localStorage (local au navigateur)
