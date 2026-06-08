# Brief : faire évoluer FutEasy pour qu'il fonctionne comme FutGenie

## Contexte
Je veux que mon extension **FutEasy** (dépôt `Tidjanijr/FUTEASY`) reproduise le fonctionnement
de l'extension concurrente **FutGenie** pour EA FC Ultimate Team (DCE/SBC).
Voici l'analyse détaillée de captures d'écran et vidéos de FutGenie en action — implémente
directement ces fonctionnalités dans FutEasy, sans poser de questions de clarification sur
"où est le code" : il est dans ce dépôt.

## Fonctionnalités observées chez FutGenie à reproduire

### 1. Overlay de soumission en lot (le plus visible dans les vidéos)
Quand l'utilisateur lance "Appliquer" sur plusieurs solutions DCE/SBC d'un coup :
- Un panneau modal apparaît par-dessus la grille de joueurs/solutions, avec une bordure dorée
  arrondie
- Logo central animé (icône, légère pulsation/respiration)
- Une pile de lignes de log qui défilent vers le haut, format exact :
  `Soumission de {nom du DCE} - {nom du segment} ({n} sur {total})...`
  Exemples vus : "Soumission de Renfort Bronze quotidien - Renfort Bronze quotidien (7 sur 20)...",
  "Soumission de Renfort 84+ x10 - Renfort 84+ x10 (3 sur 3)..."
- La ligne la plus récente est en blanc vif et en haut de la pile, les anciennes s'estompent
  progressivement (opacité dégressive / fondu vers le bas)
- Bouton "Annuler" au centre du modal pour interrompre le processus
- Le bouton principal en bas de l'écran affiche la progression globale en temps réel,
  ex: "Appliquer (3/3)" qui s'incrémente à chaque soumission validée

**Implémentation suggérée :**
- Composant overlay modal réutilisable injecté dans le DOM par-dessus la liste existante
- Boucle de soumission **séquentielle** (pas en parallèle, pour respecter les limites EA) :
  pour chaque solution → POST à l'API EA → attendre la réponse → ajouter une ligne de log,
  incrémenter le compteur, mettre à jour le bouton → délai avant la suivante
- `AbortController` pour permettre l'annulation propre via le bouton "Annuler"
- Auto-scroll du conteneur de logs (la dernière ligne toujours visible en haut)

### 2. Tableau de bord principal de l'extension ("FUTGenie" → équivalent "FutEasy")
Page d'accueil de l'extension avec :
- En-tête : nom de l'extension + bouton paramètres (icône engrenage)
- Bloc **"Statistiques"** avec 5 cartes/tuiles :
  - 🔒 Joueurs verrouillés — ex: "59 joueurs verrouillés"
  - 👤 Équipes DCE générées aujourd'hui — ex: "23 équipes DCE générées aujourd'hui"
    (compteur quotidien, reset à minuit)
  - 🔄 DCE restants — ex: "2 / 25 DCE restants"
  - ℹ️ Version — lue depuis manifest.json, ex: "Version 2.7.1"
  - ⭐ Statut du plan — ex: "FREE" / "Premium"
- Grille de navigation 2x2 vers 4 sections : "Solveur DCE", "Analyses du club",
  "Joueurs verrouillés", "Paramètres"
- Carte "Notes de mise à jour" (changelog)
- Bandeau doré en bas de page : "Améliorer votre plan — Débloquer les fonctionnalités premium"
  (CTA vers upsell, même si FutEasy reste gratuit, on peut adapter ou retirer ce bloc)

**Implémentation suggérée :**
- Stocker les compteurs (joueurs verrouillés, DCE générés/jour, etc.) dans
  `chrome.storage.local`, avec reset quotidien basé sur la date
- Lire la version depuis `manifest.json` dynamiquement

### 3. Fonctionnalité "Joueurs verrouillés"
- Permettre d'exclure certains joueurs du solveur automatique (toggle par carte joueur,
  bouton "verrou" sur chaque ligne)
- Liste persistée localement, comptée et affichée sur le dashboard + section dédiée

### 4. Indicateur de limite de "softban" EA (anti-spam DCE)
Bandeau affiché en haut de la liste des DCE :
`Limite de softban DCE EA: Par heure 20/90 | Par jour 20/300 | Next refresh in: 52:58`
- Compter les soumissions effectuées par heure et par jour (stockage local avec timestamps)
- Countdown live avant le prochain rafraîchissement de quota
- Avertissement visuel quand on approche de la limite

### 5. Bouton "Complétion rapide"
- Action groupée en un clic qui : détecte tous les DCE/SBC complétables actuellement,
  génère les solutions pour chacun, puis les soumet en lot via l'overlay décrit au point 1

## Style visuel à respecter (cohérence avec FutEasy existant)
- Thème sombre EA FC (fond `#0f172a`/`#1a1a1a`-ish, accents dorés `#fcd34d`/`#f59e0b`)
- Boutons arrondis pleine largeur en bas d'écran (style "Annuler" / "Appliquer (n/n)")
- Garder la cohérence avec les composants déjà présents dans FutEasy

## Priorités suggérées (du plus impactant au moins urgent)
1. Overlay de soumission en lot avec logs de progression (#1) — c'est LA fonctionnalité
   visible et différenciante dans les vidéos
2. Indicateur de limite de softban (#4) — utile et simple à ajouter
3. Bouton "Complétion rapide" (#5) — dépend de #1
4. Tableau de bord stats (#2) — nécessite de nouveaux compteurs persistés
5. Joueurs verrouillés (#3) — fonctionnalité indépendante, peut venir en dernier

## Ce que je veux de toi
Implémente ces fonctionnalités directement dans le code de FutEasy (`Tidjanijr/FUTEASY`),
en commençant par le point 1 (overlay de soumission en lot), puis enchaîne sur les suivants
selon l'ordre de priorité ci-dessus. Commit et push au fur et à mesure sur la branche de
travail désignée. Pas besoin de revalider le contexte avec moi — tout est dans ce brief.
