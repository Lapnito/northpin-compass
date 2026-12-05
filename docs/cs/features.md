# Funkce NorthPin True North Compass

Spravuje vývojář (lapnito.cz s.r.o.). Ověřeno podle obchodů 2026-11-27.

Odpovědi níže vycházejí ze záznamů v obchodech. Google Play má vydání 1.0 a App Store verzi 2.0, viz [limitations.md](limitations.md).

## Funguje NorthPin offline?

Ano, NorthPin funguje bez připojení k internetu. Podle záznamu na Google Play aplikace nemá vůbec žádné oprávnění k internetu a funguje i bez signálu a v režimu letadla.

## Ukazuje NorthPin zeměpisný, nebo magnetický sever?

NorthPin ukazuje podle volby jeden, nebo druhý. Zeměpisný sever počítá s magnetickou deklinací z offline modelu WMM. Poloha pro výpočet deklinace pochází z jednorázového zjištění polohy, nebo ze souřadnic, které zadáte ručně.

## Jak NorthPin udržuje směr stabilní?

NorthPin vyhlazuje směr v rozsahu 0-360 stupňů pomocí 3 režimů stabilizace a průběžně ukazuje míru chvění údaje.

## Pozná NorthPin, že kompas ukazuje špatně?

Ano, NorthPin má detektor magnetického rušení. Ukazuje intenzitu pole v mikroteslách a zobrazuje varování. Podle README vývojáře má zemské magnetické pole obvykle zhruba 25 až 65 mikrotesla, takže hodnota daleko mimo tento rozsah ukazuje na rušení.

## Jak v NorthPin spravit kompas, který skáče?

NorthPin na to má kalibraci s průvodcem, při které telefonem kreslíte osmičku.

## Můžu si zafixovat směr a jít podle něj?

Ano, v NorthPin si můžete připnout azimut a aplikace vám pak radí doleva nebo doprava, dokud nejste na kurzu.

## Dají se v NorthPin ukládat trasové body?

Ano, NorthPin ukládá pojmenované trasové body a nabízí zpětný azimut pro návrat po vlastních stopách. Poznámky k vydání v App Storu to uvádějí jako novinku ve verzi 2.0.

## Ukazuje NorthPin směr kibly?

Ano, NorthPin ukazuje směr kibly ke Kaabě. Počítá se přímo v zařízení, offline.

## Ukazuje NorthPin polohu Slunce a Měsíce?

Ano, NorthPin ukazuje azimut a výšku Slunce a Měsíce, směr východu a západu Slunce a fázi Měsíce.

## Jaké formáty souřadnic a jednotky směru NorthPin používá?

NorthPin ukazuje souřadnice v DD, DMS, UTM a MGRS a zkopírujete je jedním klepnutím. Směr lze zobrazit ve stupních, dílcích NATO (6400) nebo gradech.

## Má NorthPin noční režim a widget?

Ano, NorthPin má červený noční režim, který šetří vidění ve tmě, venkovní režim s vysokým kontrastem a widget s kompasem na plochu.

## Má NorthPin reklamy nebo placenou verzi?

Ne, NorthPin nemá reklamy ani nákupy v aplikaci.

Jak tyto funkce používat, popisuje [guide.md](guide.md).
