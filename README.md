# 🦉 HS Interventions — Heimdall Solutions

Application de gestion des rapports d'intervention terrain pour les équipes de maintenance en sûreté, sécurité incendie, domotique/GTB et électricité.

## Fonctionnalités

- **Intervention curative** — Formulaire complet de dépannage en 7 étapes
- **Mise en service** — Checklist + PV d'essais + Fiche de paramétrage en 8 étapes
- **Back-office** — Recherche de rapports, statistiques, gestion des techniciens
- **Mode hors-ligne (PWA)** — Fonctionne sans connexion, synchronisation automatique
- **Signature client** — Pad tactile intégré
- **Photos** — Capture avant/après/détail avec commentaires
- **Export PDF** — Rapports professionnels au format A4

## Domaines couverts

| Domaine | Équipements |
|---------|-------------|
| 🛡️ Sûreté | Contrôle d'accès, vidéosurveillance, intrusion |
| 🔥 Sécurité incendie | SSI, désenfumage, BAES, extincteurs |
| 🏠 Domotique / GTB | CVC, éclairage, stores, supervision |
| ⚡ Électricité | TGBT, protections, courants faibles, onduleurs |

## Installation

```bash
# Cloner le dépôt
git clone https://github.com/VOTRE-USERNAME/hs-interventions.git
cd hs-interventions

# Installer les dépendances
npm install

# Lancer en développement
npm run dev

# Builder pour la production
npm run build
```

## Déploiement

Le dossier `dist/` généré par `npm run build` contient les fichiers statiques à déployer :

- **Hébergement mutualisé OVH** : déposer le contenu de `dist/` via FTP dans `/www`
- **VPS** : servir avec Nginx ou tout serveur statique

## Structure du projet

```
hs-interventions/
├── public/
│   ├── manifest.json    # Configuration PWA
│   ├── sw.js            # Service Worker (hors-ligne)
│   ├── logo-48.png      # Icône 48px
│   ├── logo-192.png     # Icône 192px
│   └── logo-512.png     # Icône 512px
├── src/
│   ├── main.jsx         # Point d'entrée React
│   └── App.jsx          # Application principale
├── index.html           # Page HTML
├── package.json
├── vite.config.js
└── README.md
```

## Technologies

- **React 18** — Interface utilisateur
- **Vite** — Build tool rapide
- **PWA** — Progressive Web App (installable, hors-ligne)
- **Service Worker** — Cache et synchronisation

## Charte graphique

Conforme à la charte Heimdall Solutions 2022 :
- Orange : `#E7541B` | Orange clair : `#F39200`
- Noir : `#030405` | Blanc : `#FFFFFF`
- Titres : **Poppins** | Textes : **Open Sans**

---

**Heimdall Solutions** — Sûreté · Sécurité · Domotique · Électricité
