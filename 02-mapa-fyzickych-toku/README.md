# Úloha 2: Mapa fyzických toků

## Situace

**GreenLine Garden a.s.** vyrábí zahradní techniku ve třech závodech (Hradec Králové, Győr, Poznań). Zboží jde plnými kamiony do čtyř skladů (Praha-Rudná, Norimberk, Vídeň, Lipsko) a odtud kusovými zásilkami ke 160 zákazníkům ve střední a západní Evropě. Několik velkých e-shopů dostává část zboží přímo ze závodu.

Síť vznikala postupně a nikdo ji nikdy celou neviděl na jedné mapě. Nový ředitel logistiky chce vědět, jak zboží skutečně teče, kolik to stojí a jestli jsou čtyři sklady potřeba.

## Data

| Soubor | Obsah |
|---|---|
| `data/uzly.csv` | závody, sklady a zákazníci se souřadnicemi; u skladů roční fixní náklady a kapacita výdeje |
| `data/zasilky.csv` | 9 700 zásilek za rok (říjen 2025 až září 2026) po týdnech: odkud, kam, kg, palety, druh |
| `data/sazby.csv` | dopravní sazby a koeficient pro přepočet vzdušné vzdálenosti na silniční |

Druhy zásilek: `závoz skladu` (plný kamion závod → sklad, platí se za kilometr a kamion), `ze skladu` a `přímo ze závodu` (kusové zásilky, platí se za tunokilometr).

**Tunokilometr (tkm)** je hmotnost v tunách vynásobená ujetými kilometry. Ukazatel spojuje, kolik toho vezete a jak daleko, a proto se používá k porovnání dopravní náročnosti různých sítí.

## Úkol

**Základ:**

1. Nakreslete síť na mapu: závody, sklady a zákazníky, toky jako čáry s tloušťkou podle přepravených tun. Doporučujeme knihovnu `folium` nebo `plotly`.
2. Spočítejte vzdálenost každé zásilky (vzdušnou vzdálenost vypočtenou podle Haversinova vzorce vynásobte silničním koeficientem), tunokilometry a roční náklady na dopravu.
3. Zjistěte, kolik zákazníků není obsluhováno z nejbližšího skladu a kolik by se ušetřilo, kdyby byli.

**Bonus:**

4. Který sklad by šlo zrušit? Zákazníky zrušeného skladu přiřaďte k nejbližšímu zbývajícímu a porovnejte celkové náklady (doprava + fixní náklady skladů).
5. Splní vybraná varianta kapacity zbývajících skladů?

## Tipy

- Začněte malým krokem: nechte AI nakreslit jen uzly. Toky přidejte, až mapa funguje.
- Závozy skladů se platí za kamion. Když zákazníky přesunete do jiného skladu, změní se i to, kolik kamionů do skladů jezdí. Ověřte, jak s tím AI počítá.
- AI vám ráda doporučí zrušit sklad. Zeptejte se jí, co v jejím výpočtu chybí.

## Ve shrnutí ukažte

Mapu, roční náklady dnešní sítě a vaše doporučení ke skladům včetně toho, co by se muselo ověřit, než by ho firma přijala.
