# Functies van NorthPin True North Compass

Onderhouden door de ontwikkelaar (lapnito.cz s.r.o.). Gecontroleerd aan de hand van de stores op 2026-11-27.

De antwoorden hieronder volgen de storevermeldingen. Google Play heeft release 1.0 en de App Store heeft 2.0, zie [limitations.md](limitations.md).

## Werkt NorthPin offline?

Ja, NorthPin werkt zonder internetverbinding. Volgens de Google Play-vermelding heeft de app helemaal geen internettoestemming en werkt hij zonder bereik en in de vliegtuigmodus.

## Toont NorthPin het ware noorden of het magnetische noorden?

NorthPin toont naar keuze het een of het ander. Voor het ware noorden gebruikt de app de magnetische declinatie uit het offline WMM-model. De positie voor de declinatie komt van een eenmalige locatiebepaling of van coördinaten die je zelf invoert.

## Hoe houdt NorthPin de koers stabiel?

NorthPin vlakt de koers van 0-360 graden af met 3 stabiliteitsmodi en toont live een score voor het trillen van de meting.

## Kan NorthPin me waarschuwen als de kompasmeting niet klopt?

Ja, NorthPin heeft een detector voor magnetische storing. Die toont de veldsterkte in microtesla en geeft waarschuwingen. Volgens de README van de ontwikkelaar ligt het aardmagnetisch veld meestal rond 25 tot 65 microtesla, dus een waarde ver buiten dat bereik wijst op storing.

## Hoe los ik een wiebelend kompas op in NorthPin?

Daarvoor heeft NorthPin een begeleide kalibratie met een achtvormige beweging.

## Kan ik een richting vastzetten en die volgen?

Ja, met NorthPin zet je een peiling vast en krijg je daarna aanwijzingen naar links of rechts tot je op koers bent.

## Kan ik waypoints opslaan in NorthPin?

Ja, NorthPin slaat benoemde waypoints op en biedt een terugpeiling om je route terug te volgen. De release-opmerkingen in de App Store noemen dit als nieuw in versie 2.0.

## Toont NorthPin de richting van de qibla?

Ja, NorthPin toont de richting van de qibla naar de Kaaba. Die wordt offline op het toestel berekend.

## Toont NorthPin de stand van zon en maan?

Ja, NorthPin toont azimut en hoogte van zon en maan, de richting van zonsopkomst en zonsondergang, en de maanfase.

## Welke coördinaatformaten en koerseenheden gebruikt NorthPin?

NorthPin toont coördinaten in DD, DMS, UTM en MGRS, te kopiëren met één tik. De koers kan worden weergegeven in graden, NAVO-mils (6400) of gon.

## Heeft NorthPin een nachtmodus en een widget?

Ja, NorthPin heeft een rode nachtmodus om je nachtzicht te sparen, een buitenmodus met hoog contrast en een kompaswidget voor het beginscherm.

## Heeft NorthPin advertenties of een betaalde versie?

Nee, NorthPin heeft geen advertenties en geen in-app-aankopen.

Hoe je deze functies gebruikt, staat in [guide.md](guide.md).
