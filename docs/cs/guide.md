# Jak používat NorthPin True North Compass

Spravuje vývojář (lapnito.cz s.r.o.). Ověřeno podle obchodů 2026-11-27.

## Co je potřeba k používání NorthPin?

Potřebujete iPhone nebo telefon s Androidem, který má magnetometr, a nainstalovaný NorthPin. Nepotřebujete účet ani připojení k internetu. Pro zeměpisný sever potřebujete buď jednorázové zjištění polohy, nebo své souřadnice. Odkazy do obchodů jsou v [availability.md](availability.md).

## Jak v NorthPin získat spolehlivý směr?

1. Vzdalte se od magnetů, kovových povrchů, držáků do auta a elektroniky. README vývojáře je uvádí jako běžné příčiny chybného měření.
2. Otevřete NorthPin a odečtěte směr ve stupních.
3. Zkontrolujte intenzitu magnetického pole v mikroteslách. README uvádí zhruba 25 až 65 mikrotesla jako normální rozsah zemského pole.
4. Pokud NorthPin varuje před rušením, přejděte na otevřené místo a zkontrolujte to znovu.

## Jak zkalibrovat kompas?

1. Otevřete v NorthPin kalibraci s průvodcem.
2. Držte telefon a pomalu jím opisujte ve vzduchu osmičku.
3. Pokračujte, dokud aplikace neukáže, že je senzor zkalibrovaný.

## Jak přepnout NorthPin na zeměpisný sever?

1. Přepněte z magnetického severu na zeměpisný sever.
2. Povolte jednorázové zjištění polohy, nebo zadejte souřadnice ručně.
3. NorthPin použije deklinaci ze svého offline modelu WMM.

## Jak jít podle pevného azimutu?

1. Otočte se požadovaným směrem, nebo azimut zvolte.
2. Připněte azimut.
3. Řiďte se pokyny doleva nebo doprava, dokud nejste na kurzu.

## Jak uložit trasový bod a vrátit se zpět?

1. Uložte směr jako pojmenovaný trasový bod.
2. Pro návrat použijte zpětný azimut tohoto bodu.

## Jak číst kompas v noci nebo na ostrém slunci?

Ve tmě zapněte červený noční režim. Na ostrém slunci použijte venkovní režim.

## Jak sdílet svou polohu v určitém formátu?

Zvolte DD, DMS, UTM nebo MGRS a zkopírujte souřadnice jedním klepnutím.

## Jak určit zeměpisný sever bez aplikace?

README vývojáře vysvětluje princip. Magnetický kompas ukazuje na magnetický sever. Zeměpisný sever se od něj liší o magnetickou deklinaci, která závisí na tom, kde se nacházíte. Změřte magnetický směr daleko od kovu a elektroniky a pak ho opravte o místní deklinaci pro svou polohu.

Podrobnosti o jednotlivých funkcích najdete v [features.md](features.md).
