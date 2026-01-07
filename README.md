# 📱 L'Art de la Guerre du CISO - 49 Stratagèmes
## Progressive Web App Mobile

---

## 🎯 Description

Application mobile PWA affichant quotidiennement l'un des 49 stratagèmes de votre livre "L'Art de la Guerre du CISO". Chaque stratagème transpose une citation de Sun Tzu en principe de cybersécurité moderne.

## ✨ Fonctionnalités Complètes

### Navigation & Organisation
- **49 Stratagèmes** classés en 3 catégories :
  - 🗡️ **Offensifs** : Red team, pentest, threat hunting
  - 🛡️ **Défensifs** : Hardening, monitoring, architecture
  - 🔄 **Adaptatifs** : Résilience, apprentissage, évolution
- **Progression visuelle** : Barre de progression (1/49 → 49/49)
- **Navigation temporelle** : Parcourir tous les stratagèmes
- **Stratagème du jour** : Rotation automatique quotidienne

### Personnalisation
- **Favoris** : Sauvegarde des stratagèmes importants
- **Statistiques** : Suivi des stratagèmes lus et favoris
- **Mode sombre/clair** : Confort visuel optimal
- **Recherche avancée** : Par mot-clé, thème ou catégorie

### Partage & Collaboration  
- **Partage direct** : Via apps natives du téléphone
- **LinkedIn optimisé** : Hashtags cybersécurité automatiques
- **Copie formatée** : Pour emails et documents

### Technologies
- **100% Offline** : Fonctionne sans connexion
- **Installation native** : Icône sur l'écran d'accueil
- **Responsive** : Optimisé mobile et tablette
- **PWA complète** : Service Worker, manifest, cache

---

## 📲 Installation Rapide

### Sur Android
1. Ouvrez Chrome et accédez à l'application
2. Menu ⋮ → "Ajouter à l'écran d'accueil"
3. Confirmez l'installation
4. L'app apparaît comme une app native

### Sur iOS (iPhone/iPad)
1. Ouvrez Safari et accédez à l'application  
2. Appuyez sur le bouton Partager ⬆️
3. "Sur l'écran d'accueil" → "Ajouter"
4. L'app s'installe avec son icône

---

## 🚀 Déploiement

### Option 1 : GitHub Pages (Gratuit)
```bash
# 1. Créez un repository GitHub
# 2. Uploadez les 3 fichiers :
- art-guerre-ciso-v2.html (renommer en index.html)
- manifest.json
- sw.js

# 3. Settings → Pages → Source: main branch
# 4. Votre app sera disponible sur :
https://[votre-username].github.io/art-guerre-ciso/
```

### Option 2 : Netlify (Gratuit)
```bash
# 1. Créez un compte Netlify
# 2. Drag & drop des 3 fichiers
# 3. URL personnalisée disponible immédiatement
```

### Option 3 : Serveur Personnel
```bash
# Nginx configuration
server {
    listen 443 ssl http2;
    server_name ciso.votredomaine.com;
    
    root /var/www/art-guerre-ciso;
    index index.html;
    
    # SSL (requis pour PWA)
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # Headers PWA
    add_header Service-Worker-Allowed /;
}
```

### Option 4 : Firebase Hosting
```bash
# Installation
npm install -g firebase-tools
firebase init hosting
firebase deploy
```

---

## 📁 Structure des Fichiers

```
art-guerre-ciso/
├── index.html        # Application principale (49 stratagèmes)
├── manifest.json     # Configuration PWA
└── sw.js            # Service Worker (cache offline)
```

---

## 🎨 Personnalisation Avancée

### Modifier les Stratagèmes
Dans `index.html`, recherchez le tableau `stratagemes` :
```javascript
const stratagemes = [
    {
        id: 1,
        numero: 1,
        sunTzu: "Citation originale...",
        ciso: "Transposition CISO...",
        chapitre: "Nom du chapitre",
        theme: "Thématique",
        categorie: "offensive|defensive|adaptive"
    },
    // ... 48 autres stratagèmes
];
```

### Changer les Couleurs
Modifiez les variables CSS :
```css
:root {
    --primary: #1a1a2e;      /* Fond principal */
    --accent: #0f4c75;       /* Couleur d'accent */
    --highlight: #3282b8;    /* Surbrillance */
    --gold: #ffd700;         /* Favoris */
    --red: #e74c3c;          /* Offensif */
}
```

### Ajouter un Logo Personnalisé
Dans `manifest.json`, remplacez les icônes SVG par vos images :
```json
"icons": [
    {
        "src": "logo-192.png",
        "sizes": "192x192",
        "type": "image/png"
    }
]
```

---

## 🔧 Fonctionnalités Techniques

### Service Worker
- Cache automatique des ressources
- Fonctionnement 100% offline
- Mise à jour transparente

### Local Storage
- Sauvegarde des favoris
- Historique de consultation
- Préférences utilisateur
- Statistiques d'utilisation

### Manifest PWA
- Installation native
- Plein écran
- Orientation portrait
- Thème et couleurs

---

## 📊 Analytics (Optionnel)

Pour ajouter Google Analytics :
```html
<!-- Ajouter avant </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

---

## 🛡️ Sécurité

### Headers Recommandés
```nginx
# Content Security Policy
add_header Content-Security-Policy "default-src 'self'";

# Anti-clickjacking
add_header X-Frame-Options "SAMEORIGIN";

# XSS Protection
add_header X-XSS-Protection "1; mode=block";
```

### HTTPS Obligatoire
PWA nécessite HTTPS (sauf localhost) pour :
- Service Worker
- Installation native
- API de partage

---

## 📱 Compatibilité

| Plateforme | Version Minimum | Support |
|------------|----------------|---------|
| iOS Safari | 11.3+ | ✅ Complet |
| Android Chrome | 73+ | ✅ Complet |
| Samsung Internet | 6.2+ | ✅ Complet |
| Edge Mobile | 79+ | ✅ Complet |
| Firefox Mobile | 68+ | ⚠️ Pas d'installation |

---

## 🚦 Utilisation Quotidienne

### Pour les Utilisateurs
1. **Chaque matin** : Nouveau stratagème automatique
2. **Explorer** : Parcourir les 49 stratagèmes
3. **Favoris** : Sauvegarder les plus pertinents
4. **Partager** : Sur LinkedIn avec hashtags
5. **Rechercher** : Par mot-clé ou catégorie

### Pour les CISO
- **Formation** : Support de sensibilisation équipes
- **Réflexion** : Guide stratégique quotidien
- **Communication** : Contenu LinkedIn prêt à partager
- **Leadership** : Principes de management cyber

---

## 💡 Cas d'Usage Professionnels

### En Comité de Direction
- Présenter un stratagème pertinent
- Illustrer une décision stratégique
- Sensibiliser aux enjeux cyber

### Formation SOC
- Un stratagème par jour en briefing
- Support de discussion d'équipe
- Renforcement culture sécurité

### Communication LinkedIn
- Post quotidien automatisé
- Thought leadership CISO
- Engagement communauté InfoSec

---

## 📈 Évolutions Futures

### Roadmap Suggérée
- [ ] Notifications push quotidiennes
- [ ] Mode quiz interactif
- [ ] Statistiques avancées
- [ ] Export PDF des favoris
- [ ] API pour intégration Slack/Teams
- [ ] Version multilingue
- [ ] Commentaires collaboratifs
- [ ] Intégration calendrier

---

## 🤝 Support & Contact

### Problème Technique ?
1. Vérifiez la connexion HTTPS
2. Videz le cache navigateur
3. Réinstallez l'application

### Contribution
Les 49 stratagèmes sont votre propriété intellectuelle.
L'application est personnalisable selon vos besoins.

---

## 📜 Licence

© Alexandre - L'Art de la Guerre du CISO
Application développée sur mesure pour votre livre.

---

## 🎯 Message de l'Auteur

*"Transformer la sagesse millénaire de Sun Tzu en principes modernes de cybersécurité. Chaque stratagème est une leçon, chaque jour une opportunité d'excellence."*

**#Cybersecurity #CISO #InfoSec #Leadership #ZeroTrust**

---

Bonne utilisation de votre application mobile !
