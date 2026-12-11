# 🎓 CESI Suite — Modernisation ENT, Moodle & Scenari

> **Userscript Tampermonkey** complet conçu pour moderniser, fluidifier et sublimer l'environnement numérique de travail des étudiants du **CESI** (Portail ENT, Plateforme Moodle et Lecteurs de cours Scenari Topaze & Moodle Opale).

> 🤖 **Note sur la conception** : Ce projet a été développé et optimisé avec l'aide d'une **IA** (Google DeepMind / Antigravity).

---

## 🚀 Qu'est-ce que ça change ?

### 1. Tableau de bord ENT (`/accueil-apprenant`)
- **Design moderne et épuré** : Remplacement complet du thème Drupal natif par une interface élégante et aérée inspirée des standards web actuels.
- **Emploi du temps intelligent** : Affichage clair par jour, indication en temps réel des cours « En cours » et « Terminés », salles et intervenants bien mis en valeur.
- **Accès directs & Sélecteur de formation** : Liens directs vers vos cours, Moodle, notes, carte étudiante et dossier de synthèse en 1 clic, avec choix de votre formation (`/rechercher-une-formation`) mémorisé dans le menu profil et sur la page Dossiers de synthèse.
- **Mode Sombre / Mode Clair en 1 clic** : Bascule instantanée via le bouton Lune/Soleil dans la barre supérieure, avec mémorisation de votre préférence.

### 2. Sous-pages, Notes & Documents ENT (`/mes-notes`, `/dossiers-de-synthese`, `/trombinoscope`, `/ressources-numeriques`, etc.)
- **Topbar unifiée & Logo vectoriel** : Remplacement de l'ancien menu jaune encombrant par une barre de navigation fluide identique à celle du tableau de bord.
- **Aperçu PDF intégré** : Clic direct sur les relevés/dossiers de synthèse pour ouvrir une visionneuse modale sans téléchargement forcé.
- **Trombinoscope & Cartes modernes** : Grille sans trous (cartes masquées cachées), cartes d'actualités et ressources numériques propres en mode clair et sombre.

### 3. Plateforme Moodle CESI (`moodle.cesi.fr`)
- **Barre de navigation dynamique** : Détection automatique de votre parcours annuel (`A1`–`A5`, `CPI` / `Prépa`, `Bachelor`, `Mastère`, `MSc`) et du cycle correspondant (`Cycle préparatoire intégré`, `Cycles Ingénieurs`, etc.) avec le cycle opposé accessible dans « Plus ▾ ».
- **Harmonie visuelle** : Finies les barres d'onglets blanches aveuglantes et le texte noir illisible sur fond sombre.
- **Liste des cours sublimée** : Dans « Mes cours », favoris/masquage rapides en 1 clic, cartes stylisées et barre de recherche intégrée.
- **Raccourcis rapides dans la barre Moodle** : Accès direct vers l'ENT CESI et vos cours sans encombrer la bannière principale.
- **Contournement des pages intermédiaires** : Lancement direct des activités LTI et ressources sans devoir cliquer plusieurs fois sur « Ouvrir dans une nouvelle fenêtre ».

### 4. Lecteur de cours Scenari & Opale (Topaze, AES, etc.)
- **Navigation latérale interactive** : Menus déroulants hiérarchisés avec indicateur visuel jaune sur le module actif.
- **Accès direct aux sous-pages** : Clic direct sur le module ouvrant la première leçon (contournement de la page d'accueil vide).
- **Cartes interactives modernes** : Présentation des sous-parties en grille de cartes au lieu des listes basiques.
- **Sommaire dynamique « Sur cette page »** et barre de progression de lecture intégrée.

### 5. Connexion SSO fluide
- Masquage des transitions d'authentification (WAYF et STS Viacesi) avec passage automatique pour éviter les pages blanches ou noires bloquantes.

---

## 📸 Comparatif Avant / Après (pages principales)

### 1. Tableau de bord ENT CESI (`/accueil-apprenant`)
| Avant (Site natif) | Après (Mode Clair) | Après (Mode Sombre) |
| :---: | :---: | :---: |
| ![ENT Accueil Avant](screenshots/ent/01_accueil/avant.png) | ![ENT Accueil Clair](screenshots/ent/01_accueil/apres_light.png) | ![ENT Accueil Sombre](screenshots/ent/01_accueil/apres_dark.png) |

---

### 2. Emploi du temps ENT (`/mon-emploi-du-temps`)
| Avant (Site natif) | Après (Mode Clair) | Après (Mode Sombre) |
| :---: | :---: | :---: |
| ![ENT EDT Avant](screenshots/ent/03_edt/avant.png) | ![ENT EDT Clair](screenshots/ent/03_edt/apres_light.png) | ![ENT EDT Sombre](screenshots/ent/03_edt/apres_dark.png) |

---

### 3. Dossiers de synthèse & Aperçu PDF (`/dossiers-de-synthese`)
| Avant (Site natif) | Après (Mode Clair) | Après (Mode Sombre) |
| :---: | :---: | :---: |
| ![Dossiers Avant](screenshots/ent/05_dossiers_synthese/avant.png) | ![Dossiers Clair](screenshots/ent/05_dossiers_synthese/apres_light.png) | ![Dossiers Sombre](screenshots/ent/05_dossiers_synthese/apres_dark.png) |

---

### 4. Trombinoscope (`/trombinoscope`)
| Avant (Site natif) | Après (Mode Clair) | Après (Mode Sombre) |
| :---: | :---: | :---: |
| ![Trombinoscope Avant](screenshots/ent/06_trombinoscope/avant.png) | ![Trombinoscope Clair](screenshots/ent/06_trombinoscope/apres_light.png) | ![Trombinoscope Sombre](screenshots/ent/06_trombinoscope/apres_dark.png) |

---

### 5. Page d'un Cours Moodle (`/course/view.php`)
| Avant (Site natif) | Après (Mode Clair) | Après (Mode Sombre) |
| :---: | :---: | :---: |
| ![Moodle Cours Avant](screenshots/moodle/02_cours_promo/avant.png) | ![Moodle Cours Clair](screenshots/moodle/02_cours_promo/apres_light.png) | ![Moodle Cours Sombre](screenshots/moodle/02_cours_promo/apres_dark.png) |

---

### 6. Vue « Mes cours » Moodle (`/my/courses.php`)
| Avant (Site natif) | Après (Mode Clair) | Après (Mode Sombre) |
| :---: | :---: | :---: |
| ![Mes Cours Avant](screenshots/moodle/01_mes_cours/avant.png) | ![Mes Cours Clair](screenshots/moodle/01_mes_cours/apres_light.png) | ![Mes Cours Sombre](screenshots/moodle/01_mes_cours/apres_dark.png) |

---

### 7. Lecteur de cours Scenari / Opale
| Avant (Lecteur natif) | Après (Mode Clair) | Après (Mode Sombre) |
| :---: | :---: | :---: |
| ![Lecteur Avant](screenshots/scenari/01_self_study/avant.png) | ![Lecteur Clair](screenshots/scenari/01_self_study/apres_light.png) | ![Lecteur Sombre](screenshots/scenari/01_self_study/apres_dark.png) |

---

## 🛠️ Guide d'installation pas-à-pas

Ce guide s'adresse à tout apprenant ou étudiant CESI souhaitant installer l'extension en moins de 2 minutes.

### Étape 1 : Installer l'extension Tampermonkey et activer les droits
1. Rendez-vous sur le site officiel de Tampermonkey : [tampermonkey.net](https://www.tampermonkey.net/) (ou sur le store de votre navigateur : [Chrome Web Store](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo), [Firefox Add-ons](https://addons.mozilla.org/fr/firefox/addon/tampermonkey/), Edge, etc.).
2. Cliquez sur **Ajouter à Chrome** (ou votre navigateur) puis confirmez l'installation.
3. **Accordez les droits à l'extension** (sur Chrome/Edge/Brave : clic droit sur l'icône Tampermonkey → **Gérer l'extension** → activez **« Autoriser les scripts utilisateur »** / **Mode développeur** si demandé).

---

### Étape 2 : Méthode rapide (Installation en 1 clic)
1. Cliquez directement sur ce lien d'installation :
   👉 **[Installer le script CESI Suite](https://raw.githubusercontent.com/TheGolden974/Tampermonkey-ENT-CESI/main/cesi-suite.user.js)**
2. Tampermonkey va automatiquement ouvrir un onglet de prévisualisation :
   - Cliquez sur le bouton bleu **« Installer »** (ou « Mettre à jour »).
3. C'est tout ! L'extension est active et configurée pour se mettre à jour automatiquement dès qu'une nouvelle version sort.

---

### Étape 2 (Alternative) : Installation manuelle
Si vous préférez créer le script manuellement :
1. Cliquez sur l'icône **Tampermonkey** dans la barre d'outils de votre navigateur, puis sur **« Tableau de bord »**.
2. Allez dans l'onglet **« Utilitaires »** (en haut à droite).
3. Dans la section « Importer depuis une URL », collez ce lien : [https://raw.githubusercontent.com/TheGolden974/Tampermonkey-ENT-CESI/main/cesi-suite.user.js](https://raw.githubusercontent.com/TheGolden974/Tampermonkey-ENT-CESI/main/cesi-suite.user.js).
4. Cliquez sur **Installer**.

---

### Étape 3 : Activer les mises à jour automatiques
Dans l'en-tête du script, les directives suivantes assurent les futures mises à jour en direct depuis GitHub :
```javascript
// @updateURL    https://raw.githubusercontent.com/TheGolden974/Tampermonkey-ENT-CESI/main/cesi-suite.user.js
// @downloadURL  https://raw.githubusercontent.com/TheGolden974/Tampermonkey-ENT-CESI/main/cesi-suite.user.js
```

Pour **forcer la mise à jour** la première fois ou vérifier les nouvelles versions :
1. Ouvrez le menu de l'extension Tampermonkey.
2. Cliquez sur **« Rechercher les mises à jour des scripts »** (ou dans le Tableau de bord > onglet *Utilitaires* > *Vérifier les mises à jour*).

---

### Étape 4 : Profiter du résultat !
Rendez-vous sur [ent.cesi.fr/accueil-apprenant](https://ent.cesi.fr/accueil-apprenant) ou sur [moodle.cesi.fr](https://moodle.cesi.fr/) pour découvrir votre nouvelle interface ! Vous pouvez basculer entre le mode clair et le mode sombre à tout moment via l'icône de lune/soleil en haut à droite.
