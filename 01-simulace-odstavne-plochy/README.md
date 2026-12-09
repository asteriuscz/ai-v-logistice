# Úloha 1: Simulace odstavné plochy

## Situace

Překladiště **ParcelHub Ještěd** u Liberce třídí zásilky e-shopů. Kamiony přivážejí výměnné nástavby plné balíků, nejčastěji dvě najednou. Nástavba se odstaví na odstavnou plochu, terminálový tahač ji odveze k volné rampě a tam se vyloží a roztřídí. Prázdná nástavba se potom vrátí na plochu a čeká, než si ji dopravce odveze.

Plocha má dnes **50 míst** a v sezóně už nestačí. Vedení zvažuje rozšíření o 10, nebo o 20 míst a rozdíl mezi variantami je zhruba 2 miliony Kč. Vedoucí provozu přitom tvrdí, že by stačilo začít třídit dřív a domluvit se s dopravci, aby si prázdné nástavby odváželi rychleji.

Vaším úkolem je rozhodnout, kdo má pravdu, a podložit to čísly.

## Proč simulace a ne průměr

Průměrně přijede asi 60 nástaveb denně a rampy jich za den zvládnou kolem 80. Podle průměru tedy problém není. Kamiony ale jezdí hlavně v noci, kdy se netřídí, a v pondělí a po Black Friday jich přijede víc. Fronta vzniká v konkrétních hodinách a průměr ji nezachytí. Simulace přehraje provoz minutu po minutě a ukáže, kolik nástaveb na ploše skutečně stojí.

## Data

| Soubor | Obsah |
|---|---|
| `data/prijezdy_bezny_provoz.csv` | příjezdy kamionů za 4 týdny v říjnu |
| `data/prijezdy_spicka.csv` | příjezdy za 4 týdny od poloviny listopadu (včetně týdne po Black Friday) |
| `data/parametry.csv` | počet ramp, provozní doba, doby zpracování a odvozu |

Sloupce příjezdů: `kamion_id`, `prijezd` (datum a čas), `dopravce`, `odkud`, `privezene_plne_nastavby` (1 nebo 2).

Model provozu, který budete simulovat:

1. Plná nástavba přijede a zabere místo na ploše.
2. Jakmile je volná rampa **a** rampy jsou v provozu (6:00–22:00), tahač ji převeze k rampě. Tím se uvolní místo na ploše.
3. Zpracování trvá podle trojúhelníkového rozdělení s minimem 40, nejčastější hodnotou 60 a maximem 100 minut.
4. Tahač vrátí prázdnou nástavbu na plochu, kde znovu zabírá místo.
5. Prázdná nástavba čeká na odvoz 1 až 14 hodin (trojúhelníkové rozdělení, nejčastěji 5 hodin) a pak odjede.

## Úkol

**Základ:**

1. S pomocí AI napište simulaci v Pythonu. Doporučujeme knihovnu `simpy`, v Colabu ji nainstalujete příkazem `!pip install simpy`.
2. Pro běžný provoz i pro špičku spočítejte nejvyšší obsazenost plochy a **podíl času, kdy je plocha přeplněná** (víc nástaveb, než je míst).
3. Porovnejte kapacitu 50, 60 a 70 míst.

**Bonus:**

4. Zkuste dvě provozní páky bez stavění: třídění začne už ve 4:00 a dopravci odvezou prázdné nástavby o 40 % rychleji. Co pomůže víc, stavba, nebo změna provozu?
5. Simulace obsahuje náhodu. Kolikrát ji musíte spustit, aby se výsledek přestal měnit?
6. Nakreslete graf obsazenosti plochy v čase pro týden po Black Friday.

## Tipy

- Do AI vložte popis modelu z této stránky a ukázku dat. Napište, jaké ukazatele chcete dostat.
- Nejdřív ověřte, že simulace dává smysl. Při nekonečném počtu ramp by žádná plná nástavba neměla čekat. Když dáte do dat jen jeden kamion, musí se po pár hodinách plocha zase vyprázdnit.
- Pozor na provozní dobu ramp. AI na ni ráda zapomene a simulace pak vychází podezřele dobře.

## Ve shrnutí ukažte

Jakou variantu doporučujete vedení, o kolik se zlepší podíl času, kdy je plocha přeplněná, a co jste museli v kódu od AI opravit.
