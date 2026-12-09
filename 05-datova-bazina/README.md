# Úloha 5: Datová bažina

## Situace

**AquaFit Distribuce s.r.o.** je velkoobchod s instalatérským materiálem. Objednávky vede asistentka Jana v Excelu, stav objednávky označuje barvou řádku a poznámky píše, jak ji napadne. Údaje o balení jsou ve specifikacích dodavatelů (Word a PDF), v e-mailu o změně a v poznámkách skladníka Pepy.

Vedoucí logistiky potřebuje každý týden vědět:

- které objednávky jsou urgentní a ještě neodešly,
- kolik kusů a kolik palet je potřeba připravit, po odběratelích.

Dnes to Jana počítá ručně celé pondělní dopoledne. Firma chce, aby to dělala AI.

## Data

| Soubor | Obsah |
|---|---|
| `data/objednavky_listopad_2026.xlsx` | objednávky za listopad; stav je jen barva řádku, legenda je na druhém listu |
| `data/odberatele_podminky.xlsx` | slevy, splatnost, úvěrové limity a poznámky obchodníků |
| `data/Sanitec_specifikace_baleni_2026.docx` | balení výrobků dodavatele Sanitec |
| `data/HydroTherm_katalog_2026_vytah.pdf` | balení výrobků dodavatele HydroTherm |
| `data/email_zmena_baleni.eml` | e-mail o změně balení od 1. 12. 2026 |
| `data/poznamky_sklad_Pepa.docx` | poznámky skladníka |

Všechny firmy, osoby, telefony a e-maily jsou vymyšlené. Chovejte se ale, jako by byly skutečné.

## Úkol

**Krok 0, než cokoli vložíte do AI:** projděte soubory a napište si, které údaje by ve skutečné firmě do veřejné AI služby nepatřily. Rozhodněte, jak s nimi naložíte: vynecháte je, nahradíte zástupnými hodnotami (Odběratel A, B…), nebo AI pošlete jen strukturu a ukázku a necháte ji napsat kód, který spustíte sami.

**Základ:**

1. Sestavte jednu tabulku balení: kód zboží, kusů v kartonu, kartonů na paletě. Zdroje si odporují, rozhodněte, kterému věříte, a zapište proč.
2. Načtěte objednávky do čisté tabulky: jednotný kód zboží, datum jako datum, množství v kusech, stav podle barvy, příznak urgentnosti.
3. Vypište urgentní objednávky, které ještě neodešly, a kolik palet je potřeba připravit pro každého odběratele.

**Bonus:**

4. Najděte duplicitní řádky a řádky, které do dat nepatří.
5. Co by se ve firmě muselo změnit, aby tahle úloha nebyla potřeba? Navrhněte tři konkrétní pravidla pro vedení dat.

## Tipy

- Barvu buňky přečte knihovna `openpyxl` (vlastnost `fill.fgColor`). Funkce `pandas.read_excel` barvy zahodí.
- Datum `11/09/2026` může být 11. září, nebo 9. listopadu. Jak to rozhodnete?
- Text z PDF vytáhnete knihovnou `pdfplumber`, z Wordu knihovnou `python-docx`. U tak malého množství dokumentů ale může být rychlejší požádat AI, ať údaje z textu přepíše do tabulky, a pak je zkontrolovat.

## Ve shrnutí ukažte

Co jste do AI neposlali a proč, kolik nesrovnalostí v datech jste našli a seznam urgentních objednávek. Řekněte také, kolik času by vám úloha zabrala ručně.
