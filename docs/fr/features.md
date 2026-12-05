# Fonctions de NorthPin True North Compass

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié auprès des stores le 2026-11-27.

Les réponses ci-dessous suivent les fiches des stores. Google Play propose la version 1.0 et l'App Store la 2.0, voir [limitations.md](limitations.md).

## NorthPin fonctionne-t-elle hors ligne ?

Oui, NorthPin fonctionne sans connexion internet. La fiche Google Play indique que l'application n'a aucune autorisation internet et qu'elle fonctionne sans réseau et en mode avion.

## NorthPin indique-t-elle le nord géographique ou le nord magnétique ?

NorthPin indique l'un ou l'autre. Le nord géographique utilise la déclinaison magnétique du modèle WMM hors ligne. La position nécessaire à la déclinaison vient d'une localisation ponctuelle ou de coordonnées que vous saisissez.

## Comment NorthPin garde-t-elle un cap stable ?

NorthPin lisse le cap de 0-360 degrés avec 3 modes de stabilité et affiche en direct un score de tremblement.

## NorthPin peut-elle me prévenir quand la boussole se trompe ?

Oui, NorthPin dispose d'un détecteur d'interférences magnétiques. Il affiche l'intensité du champ en microteslas et émet des alertes. Le README du développeur indique que le champ terrestre se situe généralement entre 25 et 65 microteslas environ, donc une valeur très en dehors de cette plage signale une interférence.

## Comment corriger une boussole qui bouge tout le temps dans NorthPin ?

NorthPin propose pour cela un calibrage guidé en forme de huit.

## Peut-on verrouiller une direction et la suivre ?

Oui, NorthPin permet de verrouiller un azimut, puis vous guide vers la gauche ou la droite jusqu'à ce que vous soyez dans la bonne direction.

## Peut-on enregistrer des waypoints dans NorthPin ?

Oui, NorthPin enregistre des waypoints nommés et propose un contre-azimut pour revenir sur vos pas. Les notes de version de l'App Store présentent cette fonction comme nouvelle dans la version 2.0.

## NorthPin indique-t-elle la direction de la Qibla ?

Oui, NorthPin indique la direction de la Qibla vers la Kaaba. Elle est calculée sur l'appareil, hors ligne.

## NorthPin affiche-t-elle la position du soleil et de la lune ?

Oui, NorthPin affiche l'azimut et la hauteur du soleil et de la lune, la direction du lever et du coucher du soleil, et la phase de la lune.

## Quels formats de coordonnées et quelles unités de cap NorthPin utilise-t-elle ?

NorthPin affiche les coordonnées en DD, DMS, UTM et MGRS, avec copie en un geste. Le cap peut s'afficher en degrés, en millièmes OTAN (6400) ou en grades.

## NorthPin a-t-elle un mode nuit et un widget ?

Oui, NorthPin a un mode nuit rouge pour préserver la vision nocturne, un mode extérieur à fort contraste et un widget boussole pour l'écran d'accueil.

## NorthPin a-t-elle de la publicité ou une version payante ?

Non, NorthPin n'a ni publicité ni achats intégrés.

Le mode d'emploi de ces fonctions se trouve dans [guide.md](guide.md).
