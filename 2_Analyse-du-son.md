# Extraction du son Hyper/Hypoglycémique

## Introduction

Ce code implémente un pipeline d'analyse des signaux audio pour identifier et extraire des régions spécifiques correspondant à des plages de fréquences prédéfinies. Il se concentre sur l'analyse des sons hyperglycémiques et hypoglycémiques en exploitant des spectrogrammes et des techniques de filtrage fréquentiel.

## Implémentation

- **Numpy :** Manipulation des tableaux et calculs numériques.
- **Scipy :** Utilisation de la fonction spectrogram pour calculer le spectrogramme d'un signal.

## Fonctions

### 1.`calculer_spectrogramme`

**Description :** Cette fonction calcule le spectrogramme d'un signal audio, qui représente l'évolution spectrale du signal au cours du temps.

**Paramètres**
- `signal`(array) : Le signal audio à analyser.
- `fe`(int) : Fréquence d'échantillonnage du signal.
- `taille_fenetre`(int, défaut=1024) : Taille des segments pour le calcul du spectrogramme.
- `overlap` (int, défaut=512) : Recouvrement entre les fenêtres.

**Valeurs de retour**
- `frequencies`(array) : Les fréquences analysées.
- `times`(array) : Les temps associés aux segments analysés.
- `spectro`(array) : Les valeurs d'amplitude du spectrogramme.

**Exemple d'appel**
<br/>`frequencies, times, spectro = calculer_spectrogramme(signal, fe)`

### 2.`extraire_regions_specifiques`

**Descirption :** Cette fonction extrait les régions d'un signal correspondant à des plages de fréquences spécifiques et au-dessus d'un seuil d'énergie.

**Paramètres**
- `signal` (array) : Le signal filtré.
- `fe` (int) : Fréquence d'échantillonnage.
- `frequencies` (array) : Fréquences du spectrogramme.
- `times` (array) : Temps du spectrogramme.
- `spectro` (array) : Valeurs du spectrogramme.
- `plages_frequences` (list) : Liste de tuples (f_min, f_max) définissant les plages de fréquences d'intérêt.
- `seuil_facteur` (float, défaut=1.5) : Facteur multiplicatif pour définir un seuil d'énergie significative.

**Valeurs de retour**
- `signal_reduit` (array) : Partie du signal correspondant aux plages de fréquences spécifiées.
- `t_reduit` (array) : Temps associés au signal extrait.

**Fonctionnement**
1. Un masque est créé pour détecter les temps où l'énergie dans les plages spécifiées dépasse un seuil calculé dynamiquement.
2. Les indices correspondants sont utilisés pour déterminer les début et fin du signal extrait.

**Exemple d'appel**
<br/>`signal_reduit, t_reduit = extraire_regions_specifiques(signal, fe, frequencies, times, spectro, plages_frequences)`

### 3.`extraire_son_hyper_hypo`

**Description :** Fonction principale qui coordonne le calcul du spectrogramme et l'extraction des plages spécifiques pour identifier des sons hyperglycémiques ou hypoglycémiques.

**Paramètres**
- `fe` (int) : Fréquence d'échantillonnage.
- `signal_filtre` (array) : Signal audio filtré.

**Valeurs de retour**
- `fe` (int) : Fréquence d'échantillonnage du signal extrait.
- `signal_reduit` (array) : Signal extrait correspondant aux plages de fréquences spécifiques.

**Fonctionnement**

1. **Définition des plages de fréquences :** Les plages hyperglycémiques et hypoglycémiques sont définies en hertz.
   - Hyperglycémiques : (3900–4000 Hz), (4150–4300 Hz), etc.
   - Hypoglycémiques : (1280–1340 Hz), (1380–1440 Hz), etc.
2. **Calcul du spectrogramme :** Appelle calculer_spectrogramme pour générer les données spectrales.
3. **Extraction des régions spécifiques :** Utilise `extraire_regions_specifiques` pour isoler les régions d'intérêt dans le signal.

**Exemple d'appel**
<br/>`fe, signal_reduit = extraire_son_hyper_hypo(fe, signal_filtre)`

## Limites et Améliorations Potentielles

- Le seuil d'énergie pourrait être adapté dynamiquement en fonction des caractéristiques globales du signal.
- L'ajout d'autres métriques (comme la cohérence) pourrait améliorer la robustesse de l'extraction.
- Le traitement de signaux bruités pourrait bénéficier d'un pré-filtrage plus avancé.

## Conclusion

Ce code constitue une base solide pour l'analyse spectrale de signaux audio et leur classification en fonction de fréquences caractéristiques. Il peut être intégré à des systèmes de monitoring acoustique ou médical.

