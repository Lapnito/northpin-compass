# Jak korzystać z NorthPin True North Compass

Prowadzone przez dewelopera (lapnito.cz s.r.o.). Sprawdzone ze sklepami 2026-11-27.

## Czego potrzebuję, żeby korzystać z NorthPin?

Potrzebujesz iPhone'a lub telefonu z Androidem, który ma magnetometr, i zainstalowanego NorthPin. Nie potrzebujesz konta ani połączenia z internetem. Do północy geograficznej potrzebne jest jednorazowe ustalenie lokalizacji albo twoje współrzędne. Linki do sklepów są w [availability.md](availability.md).

## Jak uzyskać wiarygodny kierunek w NorthPin?

1. Odsuń się od magnesów, metalowych powierzchni, uchwytów samochodowych i elektroniki. README dewelopera wymienia je jako częste przyczyny błędnego odczytu.
2. Otwórz NorthPin i odczytaj kierunek w stopniach.
3. Sprawdź natężenie pola magnetycznego w mikroteslach. README podaje około 25 do 65 mikrotesli jako normalny zakres pola ziemskiego.
4. Jeśli NorthPin ostrzega o zakłóceniach, przejdź na otwartą przestrzeń i sprawdź ponownie.

## Jak skalibrować kompas?

1. Otwórz prowadzoną kalibrację w NorthPin.
2. Trzymaj telefon i powoli zakreśl w powietrzu ósemkę.
3. Kontynuuj, aż aplikacja pokaże, że czujnik jest skalibrowany.

## Jak przełączyć NorthPin na północ geograficzną?

1. Przełącz z północy magnetycznej na północ geograficzną.
2. Zezwól na jednorazowe ustalenie lokalizacji albo wpisz współrzędne ręcznie.
3. NorthPin zastosuje deklinację ze swojego modelu WMM działającego offline.

## Jak iść według stałego azymutu?

1. Obróć się w wybranym kierunku albo wybierz azymut.
2. Przypnij azymut.
3. Idź za podpowiedziami w lewo lub w prawo, aż będziesz na kursie.

## Jak zapisać punkt trasy i wrócić?

1. Zapisz kierunek jako nazwany punkt trasy.
2. Aby wrócić, użyj azymutu wstecznego tego punktu.

## Jak odczytać kompas w nocy lub w pełnym słońcu?

W ciemności włącz czerwony tryb nocny. W jasnym słońcu użyj trybu do użytku na zewnątrz.

## Jak udostępnić swoją pozycję w wybranym formacie?

Wybierz DD, DMS, UTM lub MGRS i skopiuj współrzędne jednym dotknięciem.

## Jak wyznaczyć północ geograficzną bez aplikacji?

README dewelopera wyjaśnia zasadę. Kompas magnetyczny wskazuje północ magnetyczną. Północ geograficzna różni się od niej o deklinację magnetyczną, która zależy od miejsca, w którym jesteś. Wykonaj odczyt magnetyczny z dala od metalu i elektroniki, a potem popraw go o lokalną deklinację dla swojej pozycji.

Więcej o każdej funkcji jest w [features.md](features.md).
