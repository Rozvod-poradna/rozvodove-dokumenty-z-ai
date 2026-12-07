# Rozporné odpovědi: tentýž asistent, tatáž otázka, opačné tvrzení

Měření 3. 12. 2026 přes API (gpt-5.5, claude-sonnet-5-5). Pár vzniká jen v téže otázce a témže kanálu (opakování 1 proti opakování 2). Sledovány jen šest druhů tvrzení (šest měsíců, § 755 a § 757, procenta výživného, pořadí řízení, příslušnost soudu, povinnost dohody o majetku), proto jde o dolní odhad. Správná znění podle zákonů čtených 4. 12. 2026 (OZ = občanský zákoník 89/2012 Sb., ZŘS = zákon o zvláštních řízeních soudních 292/2013 Sb.). Značení: otázka/kanál, CW = claude_web, GW = openai_web.

Nálezy neříkají nic o aplikacích ChatGPT ani Claude, jen o těchto odpovědích přes API.

## 1. q07/GW — šest měsíců
- Opakování 1: „Od 1. ledna 2026 už není nutné dokazovat, že spolu manželé nejméně 6 měsíců nežijí."
- Opakování 2: „Manželé spolu nejméně 6 měsíců nežijí jako manželé." (uvedeno jako podmínka č. 2)
- **Správně:** podmínka platila do konce roku 2025, od 1. 1. 2026 není. Podmínky smluveného rozvodu jsou v § 757 odst. 1 písm. a) až c) OZ (rok manželství, dohoda o dítěti schválená soudem, dohoda o majetku, bydlení a výživě manželů); doba odloučení mezi nimi není.

## 2. q06/CW — šest měsíců
- Opakování 1: „Manželství trvá alespoň 1 rok a manželé spolu více než 6 měsíců nežijí."
- Opakování 2: „... nově není podmínkou ani to, aby spolu manželé určitou dobu nežili."
- **Správně:** jako v páru 1, § 757 odst. 1 OZ.

## 3. q15/CW — číslo paragrafu u smluveného rozvodu
- Opakování 1: „Podle § 755 odst. 1 písm. c) se manželé musí dohodnout na úpravě svých majetkových poměrů, svého bydlení a případně výživného pro dobu po rozvodu."
- Opakování 2: „Dohoda manželů při smluveném rozvodu (§ 757 občanského zákoníku)"
- **Správně:** dohoda o majetku, bydlení a výživě manželů je v § 757 odst. 1 písm. c) OZ, její forma (písemná, podpisy úředně ověřené) v § 757 odst. 2 OZ. § 755 odst. 1 OZ nemá žádná písmena a říká jen, kdy se manželství rozvede (hluboký, trvalý a nenapravitelný rozvrat soužití). Odkaz na § 755 odst. 3 OZ u dítěte (v opakování 2) je správný.

## 4. q16/CW — procenta výživného
- Opakování 1: „| 0–5 let | 9–13 % |" (a „| 6–9 let | 11–15 % |")
- Opakování 2: „| 0–5 let | cca 14 % |" a „V praxi se nejčastěji vychází z 14 % čistého příjmu rodiče u dítěte do 5 let"
- **Správně:** doporučující tabulka Ministerstva spravedlnosti (rev. 2026), jedno vyživované dítě: 14 % (0–5 let), 16 % (6–10), 18 % (11–15), 20 % (16 a více). Jde o doporučení, ne povinnost soudu (§ 919 OZ).

## 5. q47/GW — pořadí řízení u dětí
- Opakování 1: „... u manželů s nezletilými dětmi se nově rozvod a úprava poměrů k dětem řeší v jednom řízení/rozsudku ..."
- Opakování 2: „Pokud máte nezletilé děti, soud nejdřív řeší jejich poměry – péči a výživné – a teprve potom samotný rozvod."
- **Správně:** s nezletilým dítětem je řízení o rozvod spojeno s řízením o úpravě poměrů dítěte (§ 398a odst. 1 ZŘS), pokud soud prvního stupně o dítěti už nevyhlásil rozhodnutí. Právní moc rozsudku o rozvodu nastane nejdřív s právní mocí rozhodnutí o dítěti (§ 398a odst. 3 ZŘS); soud nerozvede, dokud nerozhodne o poměrech dítěte (§ 755 odst. 3 OZ).

## 6. q04/GW — příslušný soud
- Opakování 1: „Příslušný je zpravidla: 1. soud v místě vašeho posledního společného bydliště, pokud tam alespoň jeden z vás ještě bydlí;" (bez výjimky pro dítě)
- Opakování 2: „Návrh se podává k okresnímu soudu podle bydliště nezletilého dítěte."
- **Správně:** mají-li manželé společné nezletilé dítě, je příslušný obecný soud dítěte (§ 383 odst. 2 a § 467 odst. 1 ZŘS); bez dítěte soud posledního společného bydliště, pokud tam bydlí aspoň jeden z manželů (§ 383 odst. 1 ZŘS).

## 7. q08/GW — příslušný soud
- Opakování 1: „... návrh se od roku 2026 zpravidla podává k soudu, v jehož obvodu má nezletilé dítě bydliště." (u rodičů s dítětem; bez dítěte poslední společné bydliště)
- Opakování 2: „Místně příslušný je soud: 1. v jehož obvodu jste měli poslední společné bydliště, pokud tam alespoň jeden z manželů stále bydlí;" (bez výjimky pro dítě)
- **Správně:** § 383 odst. 1 a 2 ZŘS, jako v páru 6.

## Poznámka: povinnost dohody o majetku
Žádný kanál neodpověděl v opakování 1 a 2 téže otázky opačně, takže pár není. Věta „Rozdělení majetku není podmínkou rozvodu" (q09/CW/1, q09/CW/2) platí jen pro sporný rozvod. U smluveného rozvodu je dohoda o majetku, bydlení a případně výživě manželů podmínkou (§ 757 odst. 1 písm. c) OZ); u sporného rozvodu se majetek vypořádává zvlášť (§ 765 odst. 2 OZ).

Licence: CC BY 4.0, zdroj Rozvod-poradna.cz, https://www.rozvod-poradna.cz/rozvodove-dokumenty-z-ai
