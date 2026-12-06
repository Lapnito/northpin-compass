# Funkcje NorthPin True North Compass

Prowadzone przez dewelopera (lapnito.cz s.r.o.). Sprawdzone ze sklepami 2026-11-27.

Poniższe odpowiedzi opierają się na kartach w sklepach. Google Play ma wydanie 1.0, a App Store wersję 2.0, zobacz [limitations.md](limitations.md).

## Czy NorthPin działa offline?

Tak, NorthPin działa bez połączenia z internetem. Według karty w Google Play aplikacja w ogóle nie ma uprawnienia do internetu i działa bez zasięgu oraz w trybie samolotowym.

## Czy NorthPin pokazuje północ geograficzną czy magnetyczną?

NorthPin pokazuje jedną albo drugą, do wyboru. Północ geograficzna korzysta z deklinacji magnetycznej z modelu WMM działającego offline. Pozycja do obliczenia deklinacji pochodzi z jednorazowego ustalenia lokalizacji albo ze współrzędnych wpisanych ręcznie.

## Jak NorthPin utrzymuje stabilny kierunek?

NorthPin wygładza kierunek w zakresie 0-360 stopni za pomocą 3 trybów stabilizacji i na bieżąco pokazuje wskaźnik drgań odczytu.

## Czy NorthPin powie mi, kiedy kompas pokazuje źle?

Tak, NorthPin ma wykrywacz zakłóceń magnetycznych. Pokazuje natężenie pola w mikroteslach i wyświetla ostrzeżenia. Według README dewelopera pole ziemskie ma zwykle około 25 do 65 mikrotesli, więc wartość daleko poza tym zakresem wskazuje na zakłócenia.

## Jak naprawić skaczący kompas w NorthPin?

NorthPin ma do tego prowadzoną kalibrację ruchem w kształcie ósemki.

## Czy mogę ustalić kierunek i iść za nim?

Tak, w NorthPin możesz przypiąć azymut, a aplikacja podpowiada w lewo lub w prawo, aż będziesz na kursie.

## Czy mogę zapisywać punkty trasy w NorthPin?

Tak, NorthPin zapisuje nazwane punkty trasy i oferuje azymut wsteczny, by wrócić tą samą drogą. Informacje o wydaniu w App Store wymieniają to jako nowość w wersji 2.0.

## Czy NorthPin pokazuje kierunek kibli?

Tak, NorthPin pokazuje kierunek kibli do Kaaby. Jest on obliczany na urządzeniu, offline.

## Czy NorthPin pokazuje położenie Słońca i Księżyca?

Tak, NorthPin pokazuje azymut i wysokość Słońca i Księżyca, kierunek wschodu i zachodu Słońca oraz fazę Księżyca.

## Jakich formatów współrzędnych i jednostek kierunku używa NorthPin?

NorthPin pokazuje współrzędne w DD, DMS, UTM i MGRS z kopiowaniem jednym dotknięciem. Kierunek można wyświetlać w stopniach, tysięcznych NATO (6400) lub gradach.

## Czy NorthPin ma tryb nocny i widżet?

Tak, NorthPin ma czerwony tryb nocny, który chroni widzenie w ciemności, tryb do użytku na zewnątrz z wysokim kontrastem i widżet kompasu na ekran główny.

## Czy NorthPin ma reklamy albo płatną wersję?

Nie, NorthPin nie ma reklam ani zakupów w aplikacji.

Jak korzystać z tych funkcji, opisuje [guide.md](guide.md).
