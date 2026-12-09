# Méthode de pronostic électoral (éprouvée Brésil 2014-2026, appliquée France 2027)

Consolidée à l’issue de scrutins réels (quatre présidentielles brésiliennes). Adossée à Shirani-Mehr, Gelman et coll. (2018), Jennings et Wlezien, Sturgis et coll., normes AAPOR.

## Lois vérifiées

- **Biais de marché** : un marché de sondages peut porter un biais structurel qui survit au changement de candidat et d’institut ; ce n’est pas un biais d’acteur.
- **Scénario d’apprentissage minoritaire** : quand une série de scrutins montre le même signe, le scénario « la configuration se rompt » reste minoritaire tant qu’aucune preuve d’apprentissage n’est mesurée.
- **Biais de stade** : une correction calibrée sur des sondages de veille sous-corrige des simulations de campagne ; toute projection distingue le stade de la mesure et le stade de l’élection.
- **MOE effective ≈ 2 × la marge publiée** : tout écart sondé inférieur à ~3,4 points est du bruit.
- **Le marginalisé avait raison** : la réputation politique d’un sondeur n’est pas une donnée méthodologique ; l’étiquette partisane ne préjuge jamais du signe de l’erreur.
- **Limite des agrégateurs établis** : ils ne corrigent pas le biais de marché ; la calibration sur résultats réels est non consensuelle par construction, assumée comme risque déclaré.

## Protocole opérationnel

0. **Adossement préalable** : revue de l’état établi de l’intelligence sur l’évaluation des sondages avant toute écriture de méthode.
1. **Normalisation en votes valides**, base de publication vérifiée sondage par sondage.
2. **Pondération** = note de fiabilité × taille d’échantillon × récence (demi-vie 14 jours, calibrée Brésil, non calibrée France).
3. **Repli bayésien** (k = 2) des biais par sondeur et par tour ; plafond de poids pour les sondeurs sans historique.
4. **Exclusions qualitatives documentées**, chaque exclusion testée pour son caractère décision-relevant.
5. **Triangulation** : bande corrigée + flux de reports mesurés + bande brute ; convergence exigée.
6. **Passes adverses obligatoires** avant tout chiffre de sortie ; scénarios concurrents évalués en h(n) explicite.
7. **Après le scrutin** : mesure du biais réel, falsification des scénarios, recalibrage complet.

## Limites déclarées (France)

- Pondération non calibrée France : ré-étalonnage post-scrutin obligatoire.
- Matrice de covariance inter-sondeurs jamais estimée.
- Demi-vie calibrée sur le seul marché brésilien.

## Sources de données (France 2027)

- Sondax (data.gouv.fr) : 61 sondages bruts (27 fév-3 déc 2026, 9 instituts, n de 788 à 13 060).
- Swipe Your President (data.gouv.fr) : médianes bimensuelles et 45 jours.
- PrésiTracker (https://presitracker.fr) : agrégateur des tests de candidats.
- La Loupe politique : sondages et marchés prédictifs.
