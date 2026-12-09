# AI v logistice: workshop TU Liberec, 14. 12. 2026

Pět malých případových studií, které logistik ve střední firmě klidně může potkat. Na každé budete 40 minut pracovat ve skupině s pomocí umělé inteligence (AI). Cílem je dojít k výsledku, který dokážete obhájit. Hotový kód jako takový tolik nevadí, když mu nerozumíte a nevíte, jestli počítá správně.

| # | Úloha | Co se naučíte | Data |
|---|---|---|---|
| 1 | [Simulace odstavné plochy](01-simulace-odstavne-plochy/) | nechat AI napsat malou simulaci a porovnat varianty investice | syntetická |
| 2 | [Mapa fyzických toků](02-mapa-fyzickych-toku/) | zobrazit síť na mapě, spočítat tunokilometry, posoudit zrušení skladu | syntetická |
| 3 | [Analýza přeprav](03-analyza-preprav/) | najít v reálných datech, co v nich je a co v nich chybí | veřejná (USAID) |
| 4 | [Předpověď poptávky e-shopu](04-predpoved-poptavky/) | porovnat jednoduché a složitější předpovědi a změřit jejich chybu | veřejná (UCI) |
| 5 | [Datová bažina](05-datova-bazina/) | dostat data z Excelu s barvami, z Wordu, PDF a e-mailu do jedné tabulky a neposlat do AI, co tam nepatří | syntetická |

Všechny firmy, osoby, telefony a e-maily v úlohách 1, 2 a 5 jsou vymyšlené.

## Jak se dostat k datům

**GitHub** je místo, kde vývojáři i analytici sdílejí kód a data. Každý projekt má svůj *repozitář*, tedy složku s historií změn. Na tuto stránku se díváte právě v repozitáři. Účet si zakládat nemusíte.

Máte dvě možnosti, jak data získat:

1. **Stáhnout všechno najednou:** nahoře na hlavní stránce repozitáře klikněte na zelené tlačítko **Code** a pak na **Download ZIP**. Soubor rozbalte.
2. **Stáhnout jeden soubor:** otevřete složku úlohy, potom složku `data`, klikněte na soubor a vpravo nahoře na ikonu stažení (*Download raw file*).

## Kde spustit kód

Nejjednodušší cesta bez instalace je **Google Colab** (https://colab.research.google.com), kde běží Python v prohlížeči a stačí k tomu účet Google.

1. *File → New notebook*.
2. Data nahrajete ikonou složky vlevo a pak *Upload*, nebo je načtete rovnou z GitHubu:

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/asteriuscz/ai-v-logistice/main/02-mapa-fyzickych-toku/data/uzly.csv")
```

3. Kód od AI vložte do buňky a spusťte ji klávesami Shift+Enter. Když skončí chybou, vložte chybové hlášení zpět do AI.

Funguje to i bez Colabu. ChatGPT, Claude, Gemini i Microsoft Copilot umějí přijmout nahraný soubor a samy si nad ním spustit Python. Ověřit, co přesně spočítaly, je ale těžší, a proto Colab doporučujeme.

## Pravidla práce s AI

1. **Nejdřív kontext, potom otázka.** Napište AI, kdo jste, co řešíte, jaká data máte (názvy sloupců a dva tři ukázkové řádky) a co chcete dostat. Krátký dotaz bez kontextu vrací obecnou odpověď.
2. **Chtějte kód, ne jen číslo.** Když AI vrátí číslo bez výpočtu, nevíte, jak k němu došla. Z kódu to vyčtete a můžete ho spustit znovu.
3. **Ověřujte.** U každého výsledku si položte otázku, jestli dává smysl řádově. Spočítejte jednu hodnotu ručně nebo v Excelu. Zeptejte se AI, jaké předpoklady udělala.
4. **Nedávejte do AI, co tam nepatří.** Osobní údaje (jména, telefony, e-maily), obchodní podmínky zákazníků, ceny a smlouvy do veřejných AI služeb nepatří. Ve firmě se řiďte tím, jaký nástroj firma schválila. Často stačí poslat AI jen strukturu dat a nechat ji napsat kód, který pak spustíte sami.
5. **Zapisujte si, co fungovalo.** Na konci budete mít 3 minuty na to, abyste ostatním ukázali výsledek, jak jste k němu došli a kde vás AI navedla špatně.

## Co ukážete ve shrnutí (3 minuty na skupinu)

- jaký je váš výsledek, v jedné větě a s číslem,
- jak jste ho ověřili,
- kde se AI spletla nebo co jste museli opravit,
- co byste potřebovali, abyste stejnou úlohu mohli dělat ve firmě každý týden.

## Zdroje veřejných dat

- **USAID Supply Chain Shipment Pricing Data** (SCMS Delivery History), U.S. Agency for International Development, volné dílo vlády USA. Původní portál data.usaid.gov už neexistuje, a proto je zde uložená kopie.
- **Online Retail II**, Daqing Chen, UCI Machine Learning Repository, 2012, https://doi.org/10.24432/C5CG6D, licence CC BY 4.0. V úloze 4 je použit agregovaný výtah.

Materiály připravil Petr Tulach (LOGIO) pro studenty logistiky na TU Liberec.
