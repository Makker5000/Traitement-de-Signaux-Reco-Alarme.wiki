*Il s'agit ici de la partie du programme qui va comparer les caractéristiques du signal gardé avec un signal de référence (pure) qui correspondrait au signal de l'alarme pour une crise d'hypo ou d'hyper. Cette comparaison se baserait sur un taux de similarité entre les 2 signaux.*

## Explication V1 : 
### Explication des Méthodes de Comparaison
#### Corrélation croisée
La corrélation croisée compare deux signaux pour évaluer leur degré de similitude en fonction de décalages temporels. Elle mesure dans quelle mesure un signal est "corrélé" avec un autre, c’est-à-dire combien de fois ils partagent des patterns similaires, mais sans être nécessairement parfaitement synchrones. Cette technique aide à reconnaître des séquences de fréquences similaires même si elles ne sont pas parfaitement alignées.

- Calcul pratique : La corrélation croisée consiste à faire glisser le signal testé le long du signal de référence et à multiplier les points correspondant dans chaque position. Plus la somme des produits est élevée, plus les signaux sont similaires.
- Limitation : Cela ne différencie pas l’ordre des notes (par exemple, deux séquences de notes similaires, mais jouées dans un ordre différent peuvent avoir une forte corrélation).

#### Distance Euclidienne
La distance euclidienne est une mesure de la différence entre deux signaux, calculée en prenant la racine carrée de la somme des carrés des différences entre chaque point des deux signaux.

- Calcul pratique : Si on représente les spectres comme des vecteurs, alors la distance euclidienne mesure la distance droite entre les points de chaque vecteur dans l'espace des fréquences.
- Limitation : Elle est très sensible aux petites différences entre les signaux, donc même un bruit mineur peut affecter ce score, et cela ne prend pas en compte les structures ou motifs.

#### Similitude Cosinus
La similitude cosinus mesure l’angle entre deux vecteurs. Si les spectres ont une forme similaire mais des valeurs d'amplitude différentes, cette méthode peut encore donner un score de similarité élevé, car elle compare les "formes" plutôt que les amplitudes.

- Calcul pratique : En représentant chaque spectre sous forme de vecteurs, le produit scalaire entre les deux spectres est calculé puis divisé par la norme des deux spectres. Le résultat est un score entre -1 et 1, où 1 signifie que les vecteurs sont identiques en orientation.
- Limitation : Comme pour la distance euclidienne, cette méthode ignore aussi l'ordre des motifs.

#### MFCC (Mel-Frequency Cepstral Coefficients)

#### STFT (Short-Time Fourier Transform)

#### DTW (Dynamic Time Warping)

#### CQT (Constant-Q transform)

### Comment Améliorer la Fiabilité et l’Efficacité du Programme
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

Cela nécessiterait d'extraire des caractéristiques audio (par exemple, les coefficients cepstraux MFCC, qui capturent bien les structures sonores) pour chaque alarme, et de les utiliser pour entraîner un modèle de classification.