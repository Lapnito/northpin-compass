# Funktionen von NorthPin True North Compass

Gepflegt vom Entwickler (lapnito.cz s.r.o.). Mit den Stores abgeglichen am 2026-11-27.

Die Antworten unten folgen den Store-Einträgen. Google Play hat Version 1.0, der App Store hat 2.0, siehe [limitations.md](limitations.md).

## Funktioniert NorthPin offline?

Ja, NorthPin funktioniert ohne Internetverbindung. Laut Google-Play-Eintrag hat die App überhaupt keine Internetberechtigung und funktioniert ohne Empfang und im Flugmodus.

## Zeigt NorthPin geografisch Nord oder magnetisch Nord an?

NorthPin zeigt beides an, je nach Wahl. Für geografisch Nord nutzt die App die magnetische Deklination aus dem Offline-Modell WMM. Die Position für die Deklination stammt aus einer einmaligen Standortbestimmung oder aus Koordinaten, die du eingibst.

## Wie hält NorthPin die Richtungsanzeige ruhig?

NorthPin glättet die Richtung von 0-360 Grad mit 3 Stabilitätsmodi und zeigt live einen Wert für das Zittern der Anzeige.

## Kann NorthPin mir sagen, wenn die Kompassanzeige falsch ist?

Ja, NorthPin hat einen Detektor für magnetische Störungen. Er zeigt die Feldstärke in Mikrotesla an und gibt Warnungen aus. Laut README des Entwicklers liegt das Erdmagnetfeld typischerweise bei etwa 25 bis 65 Mikrotesla, ein Wert weit außerhalb dieses Bereichs deutet also auf eine Störung hin.

## Wie behebe ich in NorthPin einen wackelnden Kompass?

Dafür hat NorthPin eine geführte Kalibrierung mit einer Acht-Bewegung.

## Kann ich eine Richtung festlegen und ihr folgen?

Ja, mit NorthPin kannst du eine Peilung fixieren und bekommst dann Hinweise nach links oder rechts, bis du auf Kurs bist.

## Kann ich in NorthPin Wegpunkte speichern?

Ja, NorthPin speichert benannte Wegpunkte und bietet eine Rückpeilung, um den Weg zurückzufinden. Die Versionshinweise im App Store führen das als neu in Version 2.0 auf.

## Zeigt NorthPin die Qibla-Richtung an?

Ja, NorthPin zeigt die Qibla-Richtung zur Kaaba an. Sie wird offline auf dem Gerät berechnet.

## Zeigt NorthPin den Stand von Sonne und Mond an?

Ja, NorthPin zeigt Azimut und Höhe von Sonne und Mond, die Richtung von Sonnenaufgang und Sonnenuntergang und die Mondphase an.

## Welche Koordinatenformate und Richtungseinheiten nutzt NorthPin?

NorthPin zeigt Koordinaten in DD, DMS, UTM und MGRS an, mit Kopieren per Fingertipp. Die Richtung lässt sich in Grad, NATO-Strich (6400) oder Gon anzeigen.

## Hat NorthPin einen Nachtmodus und ein Widget?

Ja, NorthPin hat einen roten Nachtmodus, der die Nachtsicht schont, einen kontrastreichen Outdoor-Modus und ein Kompass-Widget für den Homescreen.

## Hat NorthPin Werbung oder eine Bezahlversion?

Nein, NorthPin hat weder Werbung noch In-App-Käufe.

Wie du diese Funktionen nutzt, steht in [guide.md](guide.md).
