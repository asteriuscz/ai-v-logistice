# Úloha 4: Předpověď poptávky malého e-shopu

## Situace

Malý britský e-shop s dárkovým zbožím prodává hlavně menším obchodům, které nakupují ve velkém. Nákupčí potřebuje na každý týden vědět, kolik kusů které položky objednat. Dnes objednává „podle loňska a podle citu“. Majitel slyšel, že na to existují modely, a ptá se, jestli by předpověď byla lepší.

Data jsou skutečná, pocházejí z veřejné sady Online Retail II (UCI, licence CC BY 4.0). Vybrali jsme 20 položek, které se prodávaly téměř každý týden.

## Data

| Soubor | Obsah |
|---|---|
| `data/prodeje_tydne_trenovaci.csv` | týdenní prodeje 20 položek od prosince 2009 do začátku října 2011 |
| `data/prodeje_tydne_kontrolni_8_tydnu.csv` | skutečné prodeje v dalších 8 týdnech (10. 10. až 28. 11. 2011) |
| `data/polozky.csv` | popis a obvyklá cena položek |

Sloupce: `tyden` (pondělí daného týdne), `polozka`, `popis`, `kusy`, `objednavky` (počet faktur).

**Pravidlo:** kontrolní soubor otevřete až ve chvíli, kdy máte předpovědi hotové. Jinak se šidíte stejně, jako kdyby nákupčí znal budoucnost.

## Úkol

**Základ:**

1. Nakreslete prodeje několika položek v čase. Je vidět sezónnost, trend nebo náhodné výkyvy?
2. Vytvořte pro každou položku předpověď na 8 týdnů alespoň dvěma způsoby: naivně (bude se prodávat jako minulý týden) a průměrem posledních 4 týdnů.
3. Porovnejte předpovědi se skutečností pomocí **WAPE** (součet absolutních chyb vydělený součtem skutečných prodejů) a **biasu** (jestli předpověď systematicky nadhodnocuje, nebo podhodnocuje).

**Bonus:**

4. Přidejte složitější model, například exponenciální vyrovnávání (Holt nebo Holt-Winters z knihovny `statsmodels`). Je lepší než jednoduchý průměr?
5. Zkuste sezónní předpověď „jako před rokem“. Proč dopadá, jak dopadá?
6. U jedné položky navrhněte, kolik objednat, aby nákupčí měl zboží v 95 % týdnů.

## Tipy

- Kolem Vánoc byl e-shop zavřený, takže některé týdny v datech chybí. Zkontrolujte, jestli s tím kód od AI počítá.
- WAPE a bias počítejte za všechny položky dohromady, jinak u položek s malými prodeji vycházejí obrovská procenta.
- Když AI navrhne „pokročilý model strojového učení“, zeptejte se, kolik dat k tomu potřebuje. Máte 94 týdnů na položku.

## Ve shrnutí ukažte

Tabulku modelů s WAPE a biasem, který model doporučujete nákupčímu a proč, a jednu věc, kterou by do předpovědi musel přidat člověk, protože v datech není.
