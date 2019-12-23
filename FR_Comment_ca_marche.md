
Les écrans basés sur Diablo 4D disposent de fonctions graphique de base, si basiques qu'il n'y a pas de double buffer, de sorte que les zones d'affichage doivent être écrites en une seule passe pour éviter le scintillement. La plupart des jauges d'affichage avancées que vous pouvez créer sont en fait des images chargées à partir de la carte SD connectée à l'écran.

Pour construire en EFIS, nous devons faire face à deux contraintes:

* La bande passante d'affichage est limitée à 30 Mbits / seconde
* La bande passante de la carte SD est limitée à 20 Mbits / seconde

20 Mbits peuvent sembler énormes, mais ce n'est pas le cas: 200 pixels x 200 pixels x 16 bits = 640000 bits. À 30 images / seconde, cela fait un superbe ... 20Mbit / s (ou presque).

Pour cette raison, toutes les jauges d'affichage qui peuvent être gérées sans utiliser la carte SD utilisent des primitives graphiques simples (arc, rectangle): c'est le cas pour la plupart des jauges moteur.

D'autres jauges ont chacune leur propre façon de travailler:

* L'indicateur d'attitude utilise une image par combinaison Pitch / Roll. Comme cela prend plus de 4 Go de données, les fichiers .gci (fichier de ressources 4D) sont stockés sur la carte SD après la partition FAT de 64 Mo en tant que données brutes (transférées à l'aide de l'outil de 4D Systems)
* Le ruban de vitesse utilise un .gci dans la partition FAT (chaque image correspond à une position si le ruban en 1/10 (donc 100 positions)
* Le ruban d'altitude utilise le fichier .gci principal généré par l'environnement VISI
* Tous les nombre affichés utilisent le gci principal (une trame par numéro de 0 à 9)
* Le compas utilise 360 images à l'intérieur du .gci principal (une précision de 1 ° est suffisante car les circuits permettent au mieux 2 °)


Optimisations:

* Tous les affichages numériques vérifient quel chiffre a changé et ne réécrivent que ceux-ci.
* Pour toute jauge incluant l'IA, rien n'est fait s'il n'y a pas de changement.
* S'il y a tellement de changements que le temps de cycle dépasse 60 ms, les changements de moteur sont conservés pour la boucle suivante afin que la priorité soit toujours donnée à l'IA, la vitesse, l'altitude, l'ID, les jauges du moteur dans cet ordre.
* Toutes les positions d'attitude ne sont pas présentes (flèches de rappel au delà de 66° de pitch) et la précision varie de 1/3 de degré à 2 degrés en fonction de l'écart avec l'horizontale


En raison de la bande passante limitée de l'affichage, la fréquence d'images est d'environ 30 images par seconde lorsque le cap est stable, de 15 images par seconde si l'attitude et le cap changent au cours du même cycle.

# Construire les fichiers gci
L'énorme fichier gci contenant toutes les combinaisons d'attitudes est créé avec le programme JAVA Gazefismain.java. Ce programme prend l'arrière-plan de l'horizon artificiel, empile la version éclatée de la sphère de l'horizon au-dessus, la déplace vers le haut ou vers le bas en fonction de la hauteur, la fait pivoter et ajoute enfin les marqueurs statiques. Toutes les images sont écrites au format gci.

Le gci contenant le ruban22 (largeur de 22 pixels) est construit à partir de la version éclatée du ruban (tous les nombres de 0 à 9), où nous gardons la zone qui correspond à la valeur de 0,0 à 9,9 (l'image éclatée est déplacée sur le dessus d'une fenêtre de taille fixe correspondant à la partir visible du ruban)