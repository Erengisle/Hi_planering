# Hi_planering

Statiska planeringssidor som hämtar veckoplanering live från Google Sheets
(en flik per kurs) och visar den som en enkel meny + tabell.

## Struktur

- `index.html` – neutral sida på repots rot. Den länkar **inte** till
  någon klass, så ingen kan bläddra sig fram till andra klassers
  planering därifrån.
- `<ämne>/<klass>/index.html` – varje ämne får en egen toppmapp, och varje
  klass/kurskod inom ämnet en egen undermapp med en egen, självständig
  kopia av sidan. Ingen kod eller konfiguration delas mellan klasssidorna
  vid körning.
- Just nu: `hi1b/naa24`, `hi1b/nab24`, `hi1b/ek26`, `sva1/nab26`,
  `sva2/ekna25-1`, `sve3/eka24` – sex klasser, varsitt Google Sheet.

## Länkar till klassernas sidor

Varken rotsidan eller kurssidorna länkar till andra klasser (se
"Om integritet mellan kurser" nedan), så här är en samlad lista för eget
bruk:

| Kurs | Klass | URL |
|---|---|---|
| Historia 1b | NAA24 | https://erengisle.github.io/Hi_planering/hi1b/naa24/ |
| Historia 1b | NAB24 | https://erengisle.github.io/Hi_planering/hi1b/nab24/ |
| Historia 1b | EK26 | https://erengisle.github.io/Hi_planering/hi1b/ek26/ |
| Svenska som andraspråk 1 | NAB26 | https://erengisle.github.io/Hi_planering/sva1/nab26/ |
| Svenska som andraspråk 2 | EKNA25:1 | https://erengisle.github.io/Hi_planering/sva2/ekna25-1/ |
| Svenska 3 | EKA24 | https://erengisle.github.io/Hi_planering/sve3/eka24/ |

## Historia 1b läser Planeringsbas

Historia 1b-sidorna (NAA24, NAB24, EK26) och nedräknaren för de klasserna
läser planeringen från arket **Planeringsbas 2026/27**
(`1odzBFIpAbshowXc31JCKIm2bXHKjJnii41WLDiBeSm8`, delat "Alla med länken kan
visa"). Där finns en flik per klass som ett Apps Script genererar ur
kursföljd, kalender och undantag: Utdata NAA24 (gid 5), Utdata NAB24 (gid 6),
Utdata EK26 (gid 7). Även SVA1 NAB26 (Utdata NAB26, gid 10) och SVA2
EKNA25:1 (Utdata EKNA25-1, gid 12) och Svenska 3 EKA24 (Utdata EKA24, gid 14)
läser Planeringsbas. Flikarna har samma 6 kolumner och radkonventioner som
klassarken. Byt inte namn på flikarna och ta inte bort dem – sidorna hittar
dem via gid.

Reserv: med `?gammal=1` i adressen läser sidan (och nedräknaren) klassens
gamla planeringsark i stället, t.ex.
`https://erengisle.github.io/Hi_planering/hi1b/naa24/?gammal=1`. Sidan visar
då en gul rad överst.

## Utskrift per moment (för läraren)

`utskrift/` är en sida för att skriva ut ett elevblad per moment: kort
sammanfattning, veckoplanering och en begreppslista att bocka av. Sidan
länkas inte från någon klasssida.

- Adress: https://erengisle.github.io/Hi_planering/utskrift/?klass=nab26
- Välj klass och moment i fältet överst och tryck **Skriv ut / spara som PDF**
  (bäst i Chrome; välj A4 och stäng av "Sidhuvud och sidfot").
- Planeringen läses från klassens vanliga planeringsark (samma som
  planeringssidan). Momentet matchas mot kolumn A, och lov o.d. mellan
  momentets första och sista vecka kommer med.
- Allt annat läses från begreppsarket ("Begrepp svenska (planering och
  quiz)", id i `BEGREPP_SHEET`), som måste vara delat "Alla med länken kan visa":
  - fliken **Moment**: `Kurs, Klass, Moment, Nr, Rubrik, Planeringens moment,
    Sammanfattning, Provtext`. "Planeringens moment" är texten i kolumn A i
    planeringsarket. Tom Provtext = prov hittas automatiskt i planeringen.
  - fliken **Begrepp**: `Kurs, Moment, Avsnitt, Typ, Ord, Förklaring, År, Granskad`.
    Typ är `begrepp`, `textbegrepp`, `uttryck`, `instruktionsord`,
    `lässtrategi`, `författare`, `språkexempel`, `händelse` (för historia även `person`).
    Ord med ett År hamnar i en tidslinje. Samma flik är tänkt som källa för quizet.
- Ny klass: lägg till den i `CLASSES` i `utskrift/index.html`.

## Begreppsträning, Historia 1b (`hi1b/begrepp/`)

Quiz på begrepp, personer och händelser per moment. En sida för alla tre
historieklasserna; klassen väljs med `?klass=`:

- https://erengisle.github.io/Hi_planering/hi1b/begrepp/?klass=naa24
- https://erengisle.github.io/Hi_planering/hi1b/begrepp/?klass=nab24
- https://erengisle.github.io/Hi_planering/hi1b/begrepp/?klass=ek26

Utan `?klass=` får eleven välja klass själv (bara klasskoderna visas, inget
annat om klasserna). Lägen: **Flerval** (10 frågor), **Para ihop** (3 × 5 par,
med tid) och **Tidslinje** (3 omgångar, händelser med årtal). Rekord sparas
bara i elevens egen webbläsare.

Data läses från arket "Begrepp – Det moderna Sveriges framväxt" (id i
`SHEET_ID`, fliken Begrepp, gid 0), som måste vara delat "Alla med länken kan
visa". Kolumnerna läses efter position: `Moment, Avsnitt, Typ, Ord,
Förklaring, År, Granskad, Klasser`. Typ är `begrepp`, `person` eller
`händelse`. Klasser är `alla` eller klasskoder åtskilda med komma
(t.ex. `NAA24, NAB24`). Nya moment läggs till som nya rader med ett annat
värde i kolumn A; sidan visar då ett val av moment, och det sista momentet i arket är förvalt.

## Lektionsmaterial (`hi1b/lektioner/`)

Fristående lektionssidor för tavlan, med tillhörande utskriftsmaterial. De
länkas inte från någon klasssida.

**Från jordbrukssamhälle till industrisamhälle** (`hi1b/lektioner/jordbrukssamhallet/`)

- Projektorsida: https://erengisle.github.io/Hi_planering/hi1b/lektioner/jordbrukssamhallet/
  – ← → eller mellanslag byter bild, **V** visar svaret, **T** startar/pausar
  timern (förvald tid per bild), **F** helskärm. Adressen minns bilden (`#7`).
- Utskrift: https://erengisle.github.io/Hi_planering/hi1b/lektioner/jordbrukssamhallet/material.html
  – lärarblad med facit, rollkort, skiftesspel, mysteriekort, matchning,
  tidslinje, fyra hörn-skyltar, utgångsbiljetter och ordlista. Bocka ur det
  som inte ska skrivas ut. `?bara=roller,skifte` visar bara de delarna.
- Texterna ligger överst i `<script>` i respektive fil. Rutnätet i
  skiftesspelet (`VILLAGE`) finns i båda filerna – ändra på båda ställena.

## Lägga till en ny kurs/klass

1. Skapa en flik i Google Sheet (eller ett eget kalkylark) med kolumnerna
   `Moment, Vecka, <dag 1>, Läxa <dag 1>, <dag 2>, Läxa <dag 2>` – de
   två dagkolumnerna behöver inte heta Onsdag/Torsdag, det är bara de
   faktiska mötesdagarna för just den klassen. Kolumnerna läses efter
   **position**, inte namn, så ordningen måste stämma exakt. Sidan
   visar respektive läxkolumns text under etiketten **"Läxa"** direkt
   i den dagens ruta i veckokortet, bara om cellen har innehåll.
2. Dela fliken/arket som **"Alla med länken kan visa"** – sidan hämtar
   data anonymt via Google Sheets gviz-API, vilket kräver att arket är
   öppet för läsning för den som har länken.
3. Kopiera en befintlig `index.html` till `<ämne>/<klass>/index.html`,
   t.ex. `samhallskunskap/naa24/index.html` för ett nytt ämne, eller
   `hi1b/nya-klassen/index.html` för en ny klass i ett befintligt ämne.
4. Ändra i den nya filen:
   - `<title>` och rubriken i `<h1>` i headern
   - `SHEET_ID` och `GID` längst ner i `<script>`-blocket
   - Texten i `<h2>` i sidomenyn (t.ex. "Moment" eller "Vecka") – rent
     kosmetiskt, styr bara rubriken ovanför menyn, ingen kodlogik bryr
     sig om vad den säger
   - De två dagkolumnernas rubriker, `DAY1_LABEL` och `DAY2_LABEL`
     längst ner i `<script>`-blocket – sätt dem till klassens faktiska
     mötesdagar och tider, t.ex. `'Måndag 12.15 - 13.20 (60 min)'`
5. Skriv välkomsttexten direkt i arket (se "Ändra välkomsttexten" nedan) –
   du behöver alltså inte röra HTML-filen för det.
6. Committa och dela **bara** länken till den nya mappen med rätt klass,
   t.ex. `https://<ditt-github-pages-namn>/hi1b/nya-klassen/`.

## Ändra välkomsttexten

Texten under "Välkommen!" hämtas från samma flik som planeringen. Lägg
till en rad i arket med:
- kolumnen **Moment** = `Info`
- **sista kolumnen** (Läxa dag 2) = välkomsttexten

Vill du ha flera stycken, gör en radbrytning i cellen (Alt+Enter i Google
Sheets) mellan varje stycke. Raden visas aldrig i menyn eller planeringen
(precis som en rad med `Omprov` i Moment-kolumnen filtreras bort), utan
blir bara till välkomsttexten. Saknas en `Info`-rad visas texten som
redan står i `index.html`-filen (under `<div class="intro-text">`) som
standard.

Har en klass inga riktiga "moment"? Skriv bara veckonumret i
Moment-kolumnen också – då blir veckonumret rubrik för varje sida i
menyn istället för ett temanamn. (`UNIT_LABEL` i `<script>`-blocket
styr detta – sätt den till `'Vecka'` istället för `'Moment'` för en
sådan klass. Just nu använder alla sex klasser `'Moment'`.)

## Veckor som delas mellan två moment

Sidan grupperar rader strikt efter texten i kolumnen **Moment**, inte
efter vecka. Har du en vecka där ett moment avslutas och nästa moment
börjar, skriv **två rader** med samma veckonummer men olika Moment –
t.ex.:

| Moment | Vecka | Onsdag | Läxa (Onsdag) | Torsdag | Läxa (Torsdag) |
|---|---|---|---|---|---|
| 1. Första världskriget | 41 | | | | |
| 2. Mellankrigstiden | 41 | Introduktion... | | | |

Första raden hamnar sist i "Första världskrigets" tabell, andra raden
först i "Mellankrigstidens" tabell.

En rad tas alltid med så länge kolumnen **Moment** är ifylld – även om
alla övriga kolumner är helt tomma visas veckonumret ändå i tabellen.
Du behöver alltså inte skriva någon anteckning bara för att få med en
vecka. **Undantag:** är raden helt tom (varken dag- eller läxtext) och
veckonumret även förekommer på en rad under ett *annat* moment (som i
exemplet ovan), tolkas den som en ren gränsmarkering och visas inte
som ett eget kort – den bidrar ändå till momentets veckospann i
chipsen ("v.X–Y").

En rad med `Omprov` i Moment-kolumnen filtreras alltid bort, precis som
`Info`-raden.

## Sammanfattning per moment

Vill du skriva en sammanfattning för ett helt moment (t.ex. vilka
sidor eller områden som gäller inför ett prov), lägg till en rad med
**Moment** ifyllt men **Vecka lämnad tom**:

| Moment | Vecka | Onsdag | Läxa (Onsdag) | Torsdag | Läxa (Torsdag) |
|---|---|---|---|---|---|
| 1. Första världskriget | | | | | Läs sid 26–31. Kunna: orsaker till kriget, viktiga årtal. |

Sista kolumnens text visas då i en egen ruta överst i momentets vy,
ovanför veckokorten, istället för att bli en egen (tom) vecka.

## Prov och nedräkning

Ett prov hittas automatiskt när en cell innehåller något av orden
ordet **prov** (stora/små bokstäver spelar ingen roll). Ordet
"litteratursamtal" räknas inte längre som prov, eftersom lektioner som
förbereder samtalet också nämner det. Är ett litteratursamtal provet, skriv
"prov" i texten (t.ex. "Litteratursamtal (prov)"). Du behöver inte skriva något datum – det räknas ut från
veckonumret och veckodagen:

- **I en dagkolumn** (t.ex. "Prov på kap 5–6"): provet ligger den dagen,
  enligt veckodagen i kolumnrubriken (`DAY1_LABEL`/`DAY2_LABEL`).
- **Som kommentar i sista kolumnen** (Läxa dag 2, kolumn F), när provet
  ligger en annan dag än lektionsdagarna: provet räknas då alltid som
  **tisdagen** den veckan (`COMMENT_EXAM_DAY` i koden). Står provet redan
  i en dagkolumn på samma rad räknas kommentaren inte en gång till.

Året räknas ut från läsåret: vecka 27–53 hör till hösten och vecka 1–26
till våren därpå.

Obs: nästan allt som innehåller orden räknas, t.ex. "Vi avslutade provet
idag". Undantaget är "inför …prov" ("Inför kursprov", "Plugga inför
provet"), som inte räknas. Använd därför "prov" bara
när det faktiskt är ett prov. Fler ord kan läggas till i `EXAM_WORDS` i
koden.

Vill du ange datumet själv (t.ex. om provet ligger en annan dag än
lektionsdagarna) skriver du det på momentets sammanfattningsrad
(Moment ifyllt, Vecka tom) i **Läxa-kolumnen för dag 1**, i formatet
`ÅÅÅÅ-MM-DD`. Ett sådant datum går före det uträknade:

| Moment | Vecka | Onsdag | Läxa (Onsdag) | Torsdag | Läxa (Torsdag) |
|---|---|---|---|---|---|
| 1. Första världskriget | | | 2026-10-13 | | Läs sid 26–31. |

Proven visas på två ställen:

- **Momentets vy:** en markerad provrad direkt under rubriken med
  datum, vecka och nedräkning ("X dagar till provet", "Prov idag!"
  eller "Genomfört" när datumet passerat).
- **Startsidan:** listan "Prov i planeringen" med alla prov i
  terminens planering – vecka, moment, datum och nedräkning. Klick på
  ett prov öppnar momentet. Genomförda prov visas nedtonade.

## Nedräkning i lektionstid (`nedrakning/`)

Fristående sida för tavlan: `https://erengisle.github.io/Hi_planering/nedrakning/?klass=NAA24`
(eller utan `?klass=` – då skriver man in klassnamnet). Räknar ner **lektionstid**
(timmar, minuter, sekunder, tiondelar) fram till nästa prov i klassens planeringsark.
Tiden står still mellan lektionerna. Ett annat kommande prov kan väljas i menyn.

- **Lektionstider** läses från rubrikraden i arket, t.ex. `Måndag 13:45 - 14:45`.
- **Ingen lektion** när dagcellen innehåller t.ex. lov, studiedag, programdag,
  friluftsdag, utvecklingssamtal, NP, mässa, "ingen lektion", julavslutning,
  klämdag – samt röda dagar. Veckor som inte finns i arket räknas inte.
- **Ämnesfördjupning**: `Ämnesfördjupning tisdag 1/12 kl. 14.30`, `ämnesfördjupningen, tisdag: 14.30 - 16.30`
  eller bara `ämnesfördjupningen, tisdag` (då kl. 14.30) i valfri cell på veckoraden ger 2 timmar extra. Står "prov" i samma cell blir passet målet.
- **Effektiv lektionstid**: de första 10 minuterna av varje pass (rast och uppstart)
  räknas inte (`START_MIN`). Gäller även ämnesfördjupningen.
- **Målet** är början på lektionen där det står "Prov". Tidigare prov räknas inte
  som lektionstid.
- Kursnamn fungerar också: `?klass=SVA1` (NAB26), `SVA2` (EKNA25:1), `SVE3` (EKA24).
- Saknar arkets rubrikrad klockslag används `tider` i `CLASSES` (NAB26, EKNA25-1).
- Ny klass: lägg till en rad i `CLASSES` i `nedrakning/index.html`.

## Om integritet mellan kurser

Varje klass nås bara via sin egen adress – rotsidan visar ingen lista
över klasserna och kurssidorna länkar inte till varandra. Varje
klasssida är fristående och avslöjar inte andra klassers Sheet-ID i sin
källkod. Obs: om repot är publikt på GitHub kan den som letar i koden
ändå hitta mapparna – det här skyddar mot att man råkar bläddra dit,
inte mot den som aktivt söker. Observera att steg 2 ovan (delning av arket)
gör kalkylarket läsbart för vem som helst med den direkta Sheet-länken,
oavsett vilken sida som länkar dit – lägg därför inte in känsliga
uppgifter om enskilda elever i arken.
