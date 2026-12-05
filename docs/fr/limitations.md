# Ce que NorthPin True North Compass ne fait pas

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié auprès des stores le 2026-11-27.

## Quand la mesure de NorthPin n'est-elle pas fiable ?

Une mesure de NorthPin n'est pas fiable quand quelque chose près du téléphone perturbe le champ magnétique. Le README du développeur cite les coques à aimant, les tables métalliques, les supports de voiture, les haut-parleurs, les appareils électroniques et l'acier de structure des bâtiments. NorthPin affiche l'intensité du champ en microteslas et signale les interférences. Le README donne environ 25 à 65 microteslas comme plage normale de la Terre.

## Quelle est la précision de NorthPin ?

La précision dépend du magnétomètre du téléphone et de l'environnement. Le README du développeur indique que la plupart des téléphones récents atteignent 1 à 3 degrés en extérieur, dans un endroit dégagé, loin du métal et des appareils électroniques. Les fiches des stores ne donnent aucun chiffre de précision.

## NorthPin fonctionne-t-elle sur un téléphone sans magnétomètre ?

Non, NorthPin a besoin du magnétomètre du téléphone pour afficher un cap.

## La version Android est-elle la même que la version iPhone ?

Les sources ne le confirment pas. L'App Store propose la version 2.0. Google Play propose la version 1.0, mise à jour pour la dernière fois le "Mar 2, 2026" (2 mars 2026). Les waypoints, le contre-azimut, la Qibla, les données du soleil et de la lune et les formats de coordonnées supplémentaires figurent comme nouveautés dans les notes de version 2.0 de l'App Store. Le texte de la fiche Google Play les décrit aussi, mais les sources ne montrent pas que la version 1.0 pour Android les contient.

## NorthPin est-elle une carte ou un calculateur d'itinéraire ?

Les sources ne décrivent ni cartes, ni itinéraires, ni navigation guidée virage par virage. NorthPin affiche un cap, un azimut verrouillé, les directions des waypoints enregistrés et des coordonnées. Pour un itinéraire sur une carte, une application de cartographie ou une carte papier est un meilleur choix.

## Le nord géographique fonctionne-t-il sans aucune position ?

Non, NorthPin a besoin d'une position pour calculer la déclinaison. Elle l'obtient d'une localisation ponctuelle ou de coordonnées saisies à la main.

## NorthPin sauvegarde-t-elle ou synchronise-t-elle les waypoints ?

Les sources ne décrivent ni sauvegarde, ni synchronisation, ni compte.

## Quelles informations ne figurent pas dans les fiches des stores ?

- Les versions minimales d'iOS et d'Android.
- La taille du téléchargement.
- Le texte des nouveautés de la version Google Play.
- Un chiffre de précision en degrés.

## Peut-on se fier uniquement à NorthPin en pleine nature ?

Les sources ne donnent aucune garantie de sécurité. La précision dépend du magnétomètre du téléphone et de l'environnement : vérifiez l'alerte d'interférence et calibrez avant de vous fier à un cap.

## Où signaler un problème avec NorthPin ?

La fiche App Store donne cette page d'assistance : https://lapnito.cz/northpin_compass/support.html

Voir [features.md](features.md) pour ce que fait NorthPin.
