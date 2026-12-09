# Úloha 3: Analýza přeprav

## Situace

Tato data jsou skutečná. Program SCMS (Supply Chain Management System) americké vládní agentury USAID v letech 2006–2015 dodával léky a testy na HIV a AIDS do 43 zemí, většinou v Africe. Data obsahují 10 324 zásilek s náklady na dopravu, hmotností, způsobem přepravy a s plánovaným i skutečným datem dodání.

Představte si, že nastupujete jako analytik k poskytovateli logistických služeb a šéf vám dá tento export s otázkou: „Kolik nás stojí letecká doprava proti ostatním a kde máme problém s dodáním včas?“

## Data

`data/SCMS_Delivery_History_Dataset.csv`, 33 sloupců. Nejdůležitější:

| Sloupec | Význam |
|---|---|
| `Country` | cílová země |
| `Shipment Mode` | způsob přepravy (Air, Air Charter, Truck, Ocean) |
| `Vendor INCO Term` | dodací podmínka Incoterms (kdo platí dopravu a nese riziko) |
| `Scheduled Delivery Date`, `Delivered to Client Date` | plánované a skutečné datum dodání |
| `Product Group`, `Vendor` | skupina výrobků, dodavatel |
| `Line Item Value` | hodnota zboží v USD |
| `Weight (Kilograms)` | hmotnost |
| `Freight Cost (USD)` | náklady na dopravu |

## Úkol

**Základ:**

1. Kolik stojí doprava za kilogram podle způsobu přepravy? Kolikrát je letecká doprava dražší než kamionová?
2. Jaký podíl zásilek dorazil po plánovaném termínu? Liší se to podle způsobu přepravy a podle země?
3. Kolik řádků jste pro výpočet nákladů nemohli použít a proč?

**Bonus:**

4. Vyplatila by se u některých zemí kamionová nebo námořní doprava místo letecké? Co by se tím zhoršilo?
5. Vyberte jeden graf, který byste ukázali vedení, a napište k němu jednu větu závěru.

## Tipy

- Než začnete počítat, nechte AI popsat, co v datech je: datové typy, chybějící hodnoty a podivné texty v číselných sloupcích.
- Průměr a medián nákladů za kilogram se tu výrazně liší. Zjistěte proč a rozhodněte, které číslo odpovídá na otázku šéfa.
- Data jsou veřejná, takže je do AI nahrát smíte. S exportem z vlastní firmy byste stejně postupovat nesměli.

## Ve shrnutí ukažte

Tři čísla (cena za kg letecky proti kamionu, podíl zpoždění, podíl nepoužitelných řádků) a co by se muselo změnit ve sběru dat, aby analýza byla spolehlivější.
