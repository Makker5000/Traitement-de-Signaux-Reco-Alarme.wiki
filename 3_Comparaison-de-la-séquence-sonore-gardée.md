*Il s'agit ici de la partie du programme qui va comparer les caractéristiques du signal gardé avec un signal de référence (pure) qui correspondrait au signal de l'alarme pour une crise d'hypo ou d'hyper. Cette comparaison se baserait sur des taux de similarité entre les 2 signaux.*

## Explication des Méthodes de Comparaison utilisées
### Corrélation croisée
La corrélation croisée compare deux signaux pour évaluer leur degré de similitude en fonction de décalages temporels. Elle mesure dans quelle mesure un signal est "corrélé" avec un autre, c’est-à-dire combien de fois ils partagent des patterns similaires, mais sans être nécessairement parfaitement synchrones. Cette technique aide à reconnaître des séquences de fréquences similaires même si elles ne sont pas parfaitement alignées.

- Calcul pratique : La corrélation croisée consiste à faire glisser le signal testé le long du signal de référence et à multiplier les points correspondant dans chaque position. Plus la somme des produits est élevée, plus les signaux sont similaires.
- Limitation : Cela ne différencie pas l’ordre des notes (par exemple, deux séquences de notes similaires, mais jouées dans un ordre différent peuvent avoir une forte corrélation).

### Distance Euclidienne
La distance euclidienne est une mesure de la différence entre deux signaux, calculée en prenant la racine carrée de la somme des carrés des différences entre chaque point des deux signaux.

- Calcul pratique : Si on représente les spectres comme des vecteurs, alors la distance euclidienne mesure la distance droite entre les points de chaque vecteur dans l'espace des fréquences.
- Limitation : Elle est très sensible aux petites différences entre les signaux, donc même un bruit mineur peut affecter ce score, et cela ne prend pas en compte les structures ou motifs.

### Similitude Cosinus
La similitude cosinus mesure l’angle entre deux vecteurs. Si les spectres ont une forme similaire mais des valeurs d'amplitude différentes, cette méthode peut encore donner un score de similarité élevé, car elle compare les "formes" plutôt que les amplitudes.

- Calcul pratique : En représentant chaque spectre sous forme de vecteurs, le produit scalaire entre les deux spectres est calculé puis divisé par la norme des deux spectres. Le résultat est un score entre -1 et 1, où 1 signifie que les vecteurs sont identiques en orientation.
- Limitation : Comme pour la distance euclidienne, cette méthode ignore aussi l'ordre des motifs.

### Similitude Spectrogramme
On va se baser sur la continuité et l'enchainement des différentes fréquences plutôt que les amplitudes et les fréquences en communs.
Ici on va venir comparer les Spectrogramme et se baser sur l'enchainement de "notes" dans le temps par le biais de Transformée de Fourrier à court terme (STFT (Short-Time Fourier Transform)) et de la fonction `numpy.diff()`.

La fonction `numpy.diff()` calcule la différence discrète entre les éléments consécutifs d'un tableau. Lorsqu'elle est appliquée à un tableau contenant les fréquences dominantes de chaque fenêtre d'un spectrogramme, elle retourne un tableau qui contient les variations de fréquence entre ces fenêtres.

#### Concrètement :
1. Si le tableau d'entrée représente une séquence de fréquences `𝑓=[𝑓1,𝑓2,𝑓3,…,𝑓𝑛]`, alors la sortie sera un tableau contenant :

  `diff(𝑓)=[𝑓2−𝑓1,𝑓3−𝑓2,…,𝑓𝑛−𝑓𝑛−1]`

2. Ce tableau résultant indique les variations de fréquence d'une fenêtre à l'autre :

 - Un élément positif `(𝑓𝑖+1−𝑓𝑖>0)` signifie que la fréquence est montante (augmentation).
 - Un élément négatif `(𝑓𝑖+1−𝑓𝑖<0)` signifie que la fréquence est descendante (diminution).
 - Un élément nul `(𝑓𝑖+1−𝑓𝑖=0)` signifie que la fréquence est stable.

## Fonctionnement du Programme

1. Tout démarre de la fonction `runComparison()` qui va d'abord chargé les fichiers audio de **références** en les faisant passé dans la fonction `process()`. Cette fonction qui va les rééchantillonner à une fréquence de 44100Hz pour ne pas avoir des problèmes de comparaison avec les sons de Test et qui va également appliqué plusieurs filtres de "nettoyage".

2. Ensuite les sons de **références** vont passer dans la fonction `extraire_son_hyper_hypo()` qui va venir extraire le son de l'alarme parmi tout le signal audio selon les critères d'une alarme type définis par nos soins.

3. Une vérification du taux d'échantillonnage est alors faite entre nos alarmes de **références**, qui ont été traitées, et notre son de **Test**. Cette étape est crucial car cela nous permet de comparer des signaux sur base d'une échelle de référence commune au deux signaux. Si nous ne vérifions pas et ne rééchantillonnons pas nos signaux à une même fréquence il est fort probable que tout nos traitement de comparaisons soient faux. Vérifier que les signaux ont le même taux d'échantillonnage est crucial avant de les traiter, car le taux d'échantillonnage détermine la façon dont un signal analogique a été discrétisé pour devenir un signal numérique. 
 - Le taux d'échantillonnage (`𝑓𝑠`) détermine le nombre de points échantillonnés par seconde.
 - Si les signaux n'ont pas le même `𝑓𝑠`, leurs échantillons ne représentent pas les mêmes instants temporels, ce qui rend leur comparaison ou leur combinaison incohérente.
 - Exemple : un signal échantillonné à 44.1kHz (CD audio) aura 44100 échantillons par seconde, alors qu'un signal à 48kHz aura 48000. Si tu compares directement, tu compares des instants décalés.

4. Ensuite nous calculons les Transformées de Fourrier sur les sons d'alarmes de références et celui testé avec la fonction `compute_fft()`. Nous passons en paramètre un nombre de points `n_points` qui correspond à la longueur de chaque résultat de Transformée de Fourrier afin de s'assurer d'avoir les mêmes longueurs à comparer.

5. Pour palier au problème de sons potentiellement "pitché" ("augmenté" ou "diminuer" en fréquence pour chacune des fréquences de notre signal. Exemple:  un son "pitché" d'un demi ton vers le haut aura un son qui sonne plus "aigus" à l'oreille), nous passons le son **Testé** dans la fonction `align_spectra()` qui va alors réaligner le spectre fréquentiel de ce signal sur les spectres des alarmes de **références**. (Un signal "pitché" n'a pas le même spectre fréquentiel que le signal de base)

6. Nous calculons les scores de similarités du signal **Testé** au niveau fréquentiel via la fonction `calculate_similarity()` qui va évaluer les similarités sur base de plusieurs métriques (**Corrélation croisée**, **Distance Euclidienne** et **Similitude Cosinus** mentionné plus haut).

7. Nous calculons les Spectrogrammes des différentes alarmes avec un ajustement dynamique via la fonction `compute_spectrogram()`. Cela nous permet d'obtenir les Spectrogrammes des différents sons mis sur une même échelle logarithmique en `dB`.

8. Nous calculons ensuite les scores de similarité du Spectrogramme du signal **Testé** avec nos alarmes de **références** via la fonction `compare_spectrograms()`. Cette fonction va normaliser les Spectrogrammes d'entrées et faire une **Corrélation Croisée** sur leurs versions aplatie (vecteurs unidimensionnels).

9. Sur base de tout ces scores nous appelons la fonction `determine_alarm_type()` qui va venir déterminé de quel type d'alarme il s'agit, si s'en est une. Cette fonction va venir appliquer un petit filtre sur le signal en entrée afin de sélectionner une plage de fréquences correspondant à celles de nos alarmes. Pour chaque tranche temporelle de la STFT (chaque fenêtre de notre Spectrogramme) on va retenir la fréquence dominante qu'on ajoute dans un tableau. Ensuite nous passons notre tableau dans la fonction `numpy.diff()` (dont le fonctionnement est expliqué plus haut) et pour finir nous déterminons sur base de tous ces résultats de quel type d'alarme il s'agit.

10. Nous affichons ensuite les résultat en les passant à notre fonction d'affichage `generate_alarm_image()`.


---

## Comment Améliorer la Fiabilité et l’Efficacité du Programme
```
### MFCC (Mel-Frequency Cepstral Coefficients)
### CQT (Constant-Q transform)
### DTW (Dynamic Time Warping)
Le Dynamic Time Warping (DTW) est une méthode utilisée pour mesurer la similarité entre deux séries temporelles (ou signaux 1D) qui peuvent différer en vitesse ou en échelle temporelle. Elle est couramment employée dans le traitement du signal, notamment pour la reconnaissance vocale, l'analyse de données biométriques, ou tout autre domaine où il est nécessaire de comparer des séquences temporelles.

#### Concept Principal
Le DTW cherche à aligner deux séries temporelles en minimisant une mesure de dissimilarité entre elles. Contrairement à une simple comparaison point à point (comme la distance Euclidienne), le DTW autorise des décalages non linéaires dans l’axe temporel, permettant ainsi de comparer deux signaux qui ont des variations locales dans leur rythme ou leur vitesse.

#### Étapes Clés du DTW
1. Représentation des Signaux : Les deux signaux sont représentés comme des séquences de points dans un espace unidimensionnel :

𝐴=[𝑎1,𝑎2,…,𝑎𝑛] et 𝐵=[𝑏1,𝑏2,…,𝑏𝑚] où 𝐴 et 𝐵 peuvent avoir des longueurs différentes (𝑛≠𝑚).

2. Construction d’une Matrice de Distance : Une matrice 𝐷 de dimensions 𝑛×𝑚 est créée, où chaque élément 𝐷(𝑖,𝑗) représente une mesure de dissimilarité (souvent la distance Euclidienne au carré) entre les points 𝑎𝑖 et 𝑏𝑗 :

𝐷(𝑖,𝑗)=(𝑎𝑖−𝑏𝑗)^2
 
3. Définition d’un Alignement : Un chemin dans la matrice 𝐷 (appelé warp path) est une suite de points connectés qui relie 𝐷(1,1) à 𝐷(𝑛,𝑚), correspondant à un alignement entre 𝐴 et 𝐵. Chaque point dans le chemin indique quelle paire de points 𝑎𝑖 et 𝑏𝑗 est alignée.

4. Recherche du Chemin Optimal : Le chemin optimal minimise la somme des distances accumulées tout en respectant des contraintes :

 - Monotonicité : Le chemin ne peut pas reculer (il avance dans les indices de 𝐴 et 𝐵).
 - Continuité : Le chemin avance par des pas unitaires ou diagonaux.
 - Limites : Le chemin commence au coin supérieur gauche (𝐷(1,1)) et se termine au coin inférieur droit (𝐷(𝑛,𝑚)). 
La fonction de coût accumulé 𝐶(𝑖,𝑗) pour atteindre 𝐷(𝑖,𝑗) est définie par :

𝐶(𝑖,𝑗)=𝐷(𝑖,𝑗)+min⁡(𝐶(𝑖−1,𝑗),𝐶(𝑖,𝑗−1),𝐶(𝑖−1,𝑗−1)) où 𝐶(0,0)=0.

5. Retour du Résultat : Le score final est la valeur minimale dans la matrice 𝐶(𝑛,𝑚), et le chemin correspondant donne l’alignement optimal.

#### Exemple d’Application
Supposons que deux signaux représentent la même phrase dite à des vitesses différentes. Sans DTW, une comparaison directe pourrait montrer une grande dissimilarité. Avec DTW, les parties correspondant à des syllabes similaires sont alignées, compensant les différences de vitesse.

#### Avantages
 - Permet de comparer des signaux avec des variations temporelles.
 - Robuste aux distorsions locales dans les séries temporelles.
#### Limites
 - Complexité calculatoire relativement élevée (𝑂(𝑛×𝑚)).
 - Sensible au bruit et aux différences d’amplitude (requiert souvent une normalisation préalable).

#### Applications Pratiques
 - Reconnaissance vocale (aligner une prononciation avec un modèle).
 - Analyse biométrique (alignement de séquences cardiaques ou EEG).
 - Analyse de mouvements (suivi de trajectoires similaires dans la robotique).

---

Étant donné que tes alarmes hypo et hyper ont les mêmes fréquences mais un ordre de notes différent, tu pourrais essayer les techniques suivantes pour améliorer la précision de la comparaison :

1. Analyse des Séquences Temporelles
Puisque tes alarmes sont basées sur l'ordre des notes, il pourrait être plus efficace de conserver une analyse temporelle pour capturer cet ordre. Voici quelques techniques pour y parvenir :

   - Transformée de Fourier à Court Terme (STFT) : Plutôt qu'une seule FFT, la STFT permet de découper le signal en segments temporels et d'exécuter la FFT sur chaque segment. Cela te donnerait une vue spectrale évolutive au fil du temps, capturant mieux l’ordre des fréquences dans le signal.

   - Fenêtrage et Analyse Par Section : Découper ton signal en plusieurs fenêtres et analyser l’ordre des notes dans chaque fenêtre. Tu pourrais ensuite comparer la séquence temporelle de chaque fenêtre à celles de tes alarmes de référence pour voir si l’ordre est respecté.

2. Utiliser la Méthode de Dynamic Time Warping (DTW)
La DTW est bien adaptée pour des séquences ayant les mêmes éléments mais dans un ordre spécifique. DTW calcule la distance entre deux signaux en permettant des alignements non-linéaires (c’est-à-dire qu’il peut "étirer" le signal dans le temps pour trouver le meilleur alignement possible).

   - Utilité : Cela permet de gérer les différences dans le rythme ou la vitesse entre deux sons et de comparer l’ordre des motifs de fréquence.
Limitation : DTW peut être plus lent, mais il est très performant pour les signaux ayant les mêmes éléments dans un ordre légèrement décalé.

3. Appliquer un Filtrage Fréquentiel Plus Focalisé
Si certaines fréquences sont plus spécifiques aux alarmes hypo ou hyper, tu pourrais appliquer un filtre passe-bande ciblant ces fréquences avant de faire les comparaisons, pour éliminer les fréquences moins pertinentes.

4. Classifier avec un Modèle d'Apprentissage Automatique
Si tu as accès à un ensemble de données étiquetées, un modèle de classification pourrait t’aider à distinguer les alarmes de façon plus précise, même avec des petites différences. Un simple SVM (Support Vector Machine) ou un modèle KNN (k-nearest neighbors) pourrait être efficace ici.

Cela nécessiterait d'extraire des caractéristiques audio (par exemple, les coefficients cepstraux MFCC, qui capturent bien les structures sonores) pour chaque alarme, et de les utiliser pour entraîner un modèle de classification.```