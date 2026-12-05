# Comment utiliser NorthPin True North Compass

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié auprès des stores le 2026-11-27.

## De quoi ai-je besoin pour utiliser NorthPin ?

Il vous faut un iPhone ou un téléphone Android équipé d'un magnétomètre, avec NorthPin installé. Vous n'avez besoin ni de compte ni de connexion internet. Pour le nord géographique, il vous faut une localisation ponctuelle ou vos coordonnées. Les liens vers les stores sont dans [availability.md](availability.md).

## Comment obtenir un cap fiable avec NorthPin ?

1. Éloignez-vous des aimants, des surfaces métalliques, des supports de voiture et des appareils électroniques. Le README du développeur les cite comme causes fréquentes d'une mesure fausse.
2. Ouvrez NorthPin et lisez le cap en degrés.
3. Vérifiez l'intensité du champ magnétique en microteslas. Le README donne environ 25 à 65 microteslas comme plage normale du champ terrestre.
4. Si NorthPin signale une interférence, allez dans un endroit dégagé et vérifiez à nouveau.

## Comment calibrer la boussole ?

1. Ouvrez le calibrage guidé dans NorthPin.
2. Tenez le téléphone et dessinez lentement un huit dans l'air.
3. Continuez jusqu'à ce que l'application indique que le capteur est calibré.

## Comment passer NorthPin au nord géographique ?

1. Passez du nord magnétique au nord géographique.
2. Autorisez une localisation ponctuelle ou saisissez vos coordonnées à la main.
3. NorthPin applique la déclinaison de son modèle WMM hors ligne.

## Comment suivre un azimut fixe ?

1. Tournez-vous vers la direction voulue ou choisissez l'azimut.
2. Verrouillez l'azimut.
3. Suivez les indications gauche/droite jusqu'à être dans la bonne direction.

## Comment enregistrer un waypoint et revenir sur mes pas ?

1. Enregistrez la direction comme waypoint nommé.
2. Pour revenir, utilisez le contre-azimut de ce waypoint.

## Comment lire la boussole la nuit ou en plein soleil ?

Activez le mode nuit rouge dans l'obscurité. Utilisez le mode extérieur en plein soleil.

## Comment partager ma position dans un format précis ?

Choisissez DD, DMS, UTM ou MGRS et copiez les coordonnées en un geste.

## Comment trouver le nord géographique sans l'application ?

Le README du développeur explique le principe. Une boussole magnétique pointe vers le nord magnétique. Le nord géographique s'en écarte de la déclinaison magnétique, qui dépend de l'endroit où vous êtes. Prenez une mesure magnétique loin du métal et des appareils électroniques, puis corrigez-la avec la déclinaison locale de votre position.

Plus de détails sur chaque fonction dans [features.md](features.md).
