# MediMonitor — suivi des constantes vitales

Prototype web de suivi de constantes vitales. Il réunit, au même endroit, les mesures d’un patient, leur évolution et les alertes à examiner.

**Le parcours en une minute :** ouvrir un dossier fictif → ajouter une mesure → suivre son évolution → examiner une alerte dans le tableau de bord.

> Projet de démonstration, pas un outil de décision médicale. Utiliser uniquement des données fictives pour les essais et les captures.

![Tableau de bord](public/dashboard.png)

## Ce qu'il contient

- Tableau de bord avec rafraîchissement automatique des mesures
- Dossiers patients : création, modification, historique des mesures
- Mesures : température, fréquence cardiaque, saturation en oxygène, tension artérielle, fréquence respiratoire, glycémie
- Rôles : médecin, infirmier, administrateur
- Alertes classées par gravité (basse, moyenne, haute, critique) avec un statut (nouvelle, vue, résolue)
- Graphiques d'évolution
- Inscription et connexion avec JWT

## Stack

Next.js 13 (Pages Router) · React · Tailwind CSS · Recharts · MongoDB (Mongoose) · JWT · bcrypt

## Lancer en local

```bash
npm install
npm run dev        # http://localhost:3000
```

Variables d'environnement (`.env.local`) :

```bash
MONGODB_URI=
JWT_SECRET=
```

## Comment ça fonctionne

Le tableau de bord Next.js lit les dossiers, les mesures et les alertes depuis les routes API de l’application. La route des mesures enregistre les données dans MongoDB et peut créer une alerte lorsqu’une mesure sort d’un seuil configuré. L’historique est ensuite affiché sous forme de graphiques.

Pour examiner le code, commencer par [le tableau de bord](pages/dashboard.js), [l’API des mesures](pages/api/measurements/index.js) et [l’API des alertes](pages/api/alerts/index.js).

## API

| Route | Rôle |
|---|---|
| `/api/auth/register`, `/api/auth/login` | Inscription, connexion |
| `/api/patients`, `/api/patients/[id]` | Patients |
| `/api/measurements` | Mesures |
| `/api/alerts`, `/api/alerts/[id]` | Alertes |

## Captures

| Accueil | Connexion | Alertes |
|---|---|---|
| ![Accueil](public/index.png) | ![Connexion](public/login.png) | ![Alertes](public/alertes.png) |

---

Réalisé par **Ishak Korichi** · [korichi-ishak.vercel.app](https://korichi-ishak.vercel.app)
