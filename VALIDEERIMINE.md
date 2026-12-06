> **Märkus (2026-11-14):** kaustad korraldati ümber – `src/fms_sim.js`, `fms_glb.js`, `fms_lng.js` on nüüd `core/`-is, ülejäänud `src/` ja `index.html`, `fonts/` kaustas `v1/`, `proto/` on `test/proto/` (DISAIN.md osa 19). Allolevad kirjed on jäetud nii, nagu need etappides kirjutati.

# Etapp 2: prototüüp ja valideerimine

Eesmärk: enne täisteostust kontrollida, kas [DISAIN.md](DISAIN.md) loogika (osad 1–7, pidevad konveierid) töötab. Kus ei töötanud, parandati disaini.

## Mis tehti

| Fail | Sisu |
|---|---|
| [proto/fms_sim.js](test/proto/fms_sim.js) | simulaatori tuum ilma graafikata: Event List, `MinuteMan`, EventHandlerid, Planner, ummikute vältimine ja tuvastus, statistika, invariandid |
| [proto/scenarios.js](test/proto/scenarios.js) | stsenaariumid A, B, C |
| [proto/run.js](test/proto/run.js) | käivitaja: `node proto/run.js B` (valikud `A`, `B`, `C`, `C0`, teine argument = seeme) |
| [proto/test/sim.test.js](test/proto/test/sim.test.js) | testid: `npm test` |

Prototüübi piirangud: üks suletud pidev konveier; mudel on „kompileeritud“ kujul (rada = pikkus, jaamad = asukohad), ikoonidest rajavõrgu ehitamine (`Enumerate`) tuleb hiljem; rikkeid ja AGV-sid pole.

## Tulemused

Kõik jooksud kontrollivad invariante **igal simulatsiooni sekundil**: detailid ei teki ega kao, iga detaili asukoht on kooskõlas andmestruktuuridega (mõlemas suunas), mahutavused ja broneeringud ei ületa piire, seisval konveieril on põhjus, Event Listis pole töötlemata ega valesti järjestatud sündmusi.

| Test | Tulemus |
|---|---|
| **A1** üks detail korraga | tsükliaeg **440 s** – täpselt nagu käsitsi arvutatud (arvutus testi kommentaaris) ✔ |
| **A2** püsiseisund | pudelikael on pink: 10 + 300 + 10 = 320 s → 67,5 detaili 6 h jooksul; simulaator **67–68** ✔ |
| **B** näidis-PTS (2 pinki, 2 tüüpi, juhuslikud ajad) | 8 h ilma ummikuta, ~10,5 tk/h; MT2 on pudelikael (99 %), MT1 ~61 % – vastab koormusele (freesimist teeb ainult MT2) ✔ |
| **C** ristmarsruudid (A: MT1→MT2, B: MT2→MT1, puhvrid 1 koht) keskladuga | 8 h ilma lahendamatu ummikuta, parkimisi 1–3 ✔ |
| **C0** sama ilma kesklaota | ringootamine tuvastatakse ~160 s pärast ja simulatsioon peatub koos põhjusega ✔ (oodatud: selline struktuur ei saa töötada) |
| **D** korratavus | sama seeme → identne aruanne; teine seeme → erinev ✔ |
| **Invariantide kontroll** | 3 meelega tehtud viga (broneering vabastamata, alus tühjendamata, konveier ei käivitu) – kõik tabati kohe ✔ |

Puhvri mahu mõju stsenaariumis C (seeme 1, 3 alust, ummiku vältimisega):

| Puhvri maht | Läbilaskevõime | Pinkide rakendatus | Parkimisi |
|---|---|---|---|
| 1 | 6,0 tk/h | 38 % | 3 |
| 2 | 10,1 tk/h | 70 % | 1 |
| 3 | 10,9 tk/h | 77 % | 1 |

Läbilaskevõime kasvab puhvri mahuga nagu peab – simulaator käitub mõistlikult.

## Leiud ja disaini muudatused

1. **Peatsükli järjekord** (`Inc` → `MinuteMan` → sündmused) ja `GetEvent` (`Time ≤ SYSTEM_TIME`) töötavad: ükski sündmus ei jää vahele, tsükliaeg klapib sekundi täpsusega. Disain kinnitatud.
2. **Ummiku tuvastus ooteaja järgi andis valehäireid.** Stsenaariumis B pargiti 19 detaili kesklattu, kuigi ummikut polnud – pudelikaela taga ootamine on normaalne. Asendatud **tegeliku ummiku tuvastusega**: püsipunkti arvutus, millised täis puhvrid ei saa kuidagi edasi liikuda (DISAIN.md 5.3).
3. **Ainult lahendamisest (parkimisest) ei piisa.** Ilma vältimiseta pargiti ristmarsruutidel peaaegu iga detail (42 parkimist 48 valmis detaili kohta) ja kesklao täitumisel jäi süsteem lõplikult kinni – iga puhvri suuruse juures. Lisatud **ummiku vältimine**: pink alustab alles siis, kui detaili järgmise pingi koht on broneeritud (`ReserveNextBeforeStart`, vaikimisi sees). Tulemus: parkimisi 1–3, läbilaskevõime kasvas (B: 10,0 → 10,5 tk/h).
4. **Vältimine tõi uut tüüpi ummiku**: kahe pingi puhvrites on sissetulevad detailid, kumbki ootab teise pingi kohta. Tuvastus ja parkimine laiendati ka sissetulevatele detailidele.
5. **Viga `LoadMachines`-is**: pink proovis ainult järjekorras esimest detaili ja kui sellega ei saanud alustada, jäi tühjaks, kuigi teisega oleks saanud. Parandatud: võetakse esimene, millega saab alustada.
6. **Kesklao täitumine**: valmis detailid täitsid kesklao ja parkimiseks ei jäänud ruumi. Lisatud `ParkingReserve` (vaikimisi 2 kohta).
7. **Planner kui täielik ülevaatus** igal kutsel (pingid → sihtkohad → sissetoomine) osutus lihtsaks ja töökindlaks; kiirus on piisav (8 h simulatsioon ~30 ms).
8. **Struktuurne järeldus**: ühekohaliste puhvritega ristmarsruudid ilma kesklaota ummistuvad paratamatult – see on mudeli tulemus, mitte simulaatori viga. Simulaator teatab sellest selgelt.

## Mida see EI kontrolli

- Ikoonidest rajavõrgu ehitamist (`Enumerate`), mitut rada ja konnektoreid.
- Avatud konveierit.
- AGV-sid / transpordiroboteid (DISAIN.md osa 11) – stsenaariumid E ja F tulevad etapis 7.
- Rikkeid (`Crash`).
- `PlacesPerCart > 1`.

## Järeldus

Disaini osad 1–7 on pidevate konveierite jaoks **valideeritud**: loogika on analüütiliselt õige, stressi all stabiilne ja korratav. Parandused on viidud DISAIN.md-sse. Prototüübi koodi saab etapis 4 kasutada täissimulaatori alusena.

---

# Etapp 4: tootekood ja `Enumerate`

Prototüübi loogika viidi muutmata kujul faili [src/fms_sim.js](core/fms_sim.js). Uus osa on `Enumerate`, mis teeb mudelifaili ruudustikust simulatsiooni võrgu (DISAIN.md 2.1), ja andmekontroll (2.2). Testid: [test/sim.test.js](test/sim.test.js).

| Test | Tulemus |
|---|---|
| **Näidismudel** (`models/demo.fms.json`) läbi `Enumerate` | silmus 18 sirget + 4 kaart = **2114,159 cm**; jaamad FromCS 0, ToCS 700, SysOut 800, BUF2 1357,08, BUF1 1757,08 – täpselt käsitsi arvutatud ✔ |
| **A** joonisena (metrokaardi pikkustega 500 + 500 + 1000 cm) | võrk = prototüübi stsenaarium A; tsükliaeg **440 s** ja kõik valmis detailid identsed prototüübiga ✔ |
| **C** joonisena | valmis detailid ja parkimised identsed prototüübiga; **C0** (ilma kesklaota) – ummik tuvastatakse ✔ |
| Näidismudel 8 h | ilma ummikuta, **10,5 tk/h**, MT2 99 % (pudelikael), MT1 63 %, konveier liigub 76 % ajast; ~50 ms koos invariantidega ✔ |
| Suunanool | vastassuunaline nool pöörab jaamade järjekorra ümber; mitu kooskõlas noolt on lubatud, vastuolulised annavad vea ✔ |
| `EdgeLengths` | lõigu pikkuse muutmine nihutab järgmisi jaamu täpselt nii palju ✔ |
| Andmekontroll | originaali vead 1–8 ja lisakontrollid annavad vea või hoiatuse (14 negatiivset testi) ✔ |
| Statistika | pinkide olekute osakaalud ja konveieri liikumine/seis summeeruvad 1-ks; tüüpide kaupa valmis = kokku valmis; aegrida 481 punkti (0 … 28 800 s, iga 60 s) ✔ |
| Korratavus | sama seeme → identne aruanne ✔ |

**Leid.** Kui pideva raja haru on tehtud päris rajaikooniga, tuli esialgu hulk kaasvigu (kõik punktiirühendused „ühendamata“), aga mitte põhiviga. Parandus: katkise silmuse korral teisi kontrolle ei tehta ja haru lahter ei saa teadet „pole ühendatud“. Nüüd on teade lühike ja täpne: „pideval rajal … on haru“.

**Mida see EI kontrolli** (etapp 7): mitu rada, konnektorid, avatud konveier, diskreetsed rajad, `PlacesPerCart > 1`. Need annavad praegu selge vea „… pole veel toetatud (tuleb etapis 7)“.

---

# Etapp 5: animaator

Animaator ([src/anima.js](v1/src/anima.js), DISAIN.md osa 14) ainult loeb simulaatori olekut. Arvutusosa on brauserist sõltumatu ja seda testitakse Node'iga: [test/anima.test.js](test/anima.test.js).

| Test | Tulemus |
|---|---|
| **Jaam ekraanil** – iga jaama asukoht rajal → hargnemisikooni keskpunkt (näidismudel ja metrokaardi lõiguga mudel) | täpsusega 0,001 ikooni ✔ |
| **Pidevus** – 20 000 punkti ümber silmuse: naaberpunktide vahe < 0,01 ikooni, ring sulgub; metrokaardi lõigul (eri pikkusega hargnemise pooled) samuti | ✔ |
| **Raja joon** – kaare punktid on nurgast kaugusel 1/2, ikooni algus ja lõpp on sisenemis- ja väljumiskülje keskel | ✔ |
| **Animaator ei mõjuta simulatsiooni** – 4 h näidismudelit sammhaaval, igal sekundil olekut lugedes | aruanne identne `SimRun`-iga ✔ |
| **Detailide kohad** – igal sekundil on iga süsteemis olev detail täpselt ühes kohas; laadimisel olev detail leiab oma `Load`-sündmuse (üle 1000 laadimise) | ✔ |
| **Event List** – võrdlus eelmise seisuga (lisandunud − kadunud = muutus), aja järjekord; kaardid: sama aeg ühes veerus FIFO, veerud ei kattu, kõik on näidatud või kokku loetud | ✔ |
| **Kiirus** – liugur ↔ kiirus, `+` / `−` sammud, ×1 ja ×1000 piirid | ✔ |
| **Brauseris** (käsitsi): EGA ja kaasaegne (hele, tume), start / paus, ×10 … ×272 liuguriga, max (8 h alla sekundi, kokkuvõte sama mis etapis 4: 10,5 tk/h), samm, järgmine sündmus, ahelloend, kaardi esiletõstmine, ⏹ → kokkuvõte → töölaud; konsoolis vigu pole | ✔ |

**Leid.** Alguses tundus, et detailid jõuavad puhvrisse aeglaselt (3 min pärast polnud ükski kohal). Kontroll Node'iga näitas, et see on mudeli käitumine: konveier seisab iga FromCS-i laadimise ajal 15 s, nii et esimene alus jõuab BUF1-ni alles ~3,5 min pärast. Animaator näitas seda õigesti (puhvri kohad broneeritud, konveier „seisab (1)“).

**Mida see EI kontrolli:** pilti ennast automaatselt (joonistamist kontrolliti silmaga), puutetundlikku ekraani, mitut rada ja diskreetseid radu (etapp 7).

---

# Etapp 6: redaktor

Redaktori loogika ([src/fms_ed.js](v1/src/fms_ed.js), DISAIN.md osa 15) muudab mudelit ja on brauserist sõltumatu – testid: [test/editor.test.js](test/editor.test.js).

## 6a: Layout ja View

| Test | Tulemus |
|---|---|
| **Automaatne ikoonivalik** – kõik 15 külgede kombinatsiooni; `IconFromPorts` on `CellPorts`-i pöördfunktsioon kõigil 11 raja ikoonil | ✔ |
| **Lohistamine** – vahelahtrid külgnaabrite kaudu (diagonaal vaheldub), tagasi liikudes kaob lõik; L-kujuline rada, raja otsast pööramine (kaar, mitte hargnemine), hargnemine, ristmik, suletud silmus (4 kaart) | ✔ |
| **Reeglid** – rada ei lähe objekti ega punktiiri sisse ega ruudustikust välja; punktiir objektist sirgele rajale annab hargnemise, kaarele ja raja otsa mitte | ✔ |
| **Objektid** – uus kirje vaikeväärtustega, sama liiki ikoon jätab andmed alles, teist liiki asendab; punktiir ↔ rada; `ToCS` loob kesklao | ✔ |
| **Kustutamine** – hargnemine ja ristmik kaotavad haru; puhvri kustutamisel nummerdatakse ülejäänud ümber ja andmed liiguvad kaasa; rada jääb alles; ruudustiku vähendamine kustutab välja jäävad ikoonid ja pingi andmed | ✔ |
| **Suunanool** – E → W → puudub; kaob, kui ikoon muutub hargnemiseks; hargnemisel ja objektil ei saa | ✔ |
| **Iga muudatuse järel** läbib mudel `CheckModel`-i | ✔ |
| **Põhitest**: näidis-PTS tühjast ruudustikust redaktori operatsioonidega (üks lohistamine silmuse jaoks, 7 objekti paletist, 5 punktiirühendust, 1 suunanool) → **samad lahtrid** kui `models/demo.fms.json`; pärast andmete lisamist sama `Enumerate`-i võrk ja **sama 8 h simulatsiooni aruanne** | ✔ |
| **Brauseris** (käsitsi), EGA ja kaasaegne: silmus nelja lohistamisega (nurgad ise), puhver ja punktiir (hargnemine tekib), suunanool, Ctrl-Z / Ctrl-Y, Shift + nooltega rada koos pöördega, kustutamine lohistades, objekti liigutamine, kerimine (13 × 7 EGA-s 6 rida), View, „(muudetud)“ töölaual ja küsimus enne Load-i; konsoolis vigu pole | ✔ |

**Leid.** Esimene versioon võttis lahtri olemasolevad küljed ikoonist. Siis muutus raja ots (sirge, millel üks külg on vaba) juurdejoonistamisel hargnemiseks, mitte kaareks. Parandus: arvesse lähevad ainult naabriga ühendatud küljed (`LinkedPorts`).

## 6b: vormid ja kontrollid

| Test | Tulemus |
|---|---|
| **Vormi kontroll** – väärtused rakenduvad ja muudatusest teatatakse (Undo); `CheckModel`-i piirid (nt 0 kohta, murdarv) tulevad õige välja juurde, mudel jääb muutmata; „pole arv“ enne `CheckModel`-i; koma ja punkt | ✔ |
| **Raja kustutamine** – ikoonid ja andmed kaovad, järgmise raja number nihkub, teised objektid jäävad | ✔ |
| **Lõik ja metrokaart** – `SegmentCells` leiab sama lõigu mis `Enumerate` (ka kaartega); pikkuse muutmine muudab silmuse pikkust täpselt `uus − mõõtkavast` võrra; tulemus on sama mis käsitsi kirjutatud `EdgeLengths` (animaatori test); asendamine ja eemaldamine | ✔ |
| **Detailid** – Copy (sügav koopia, nimi „(koopia)“), New, Flush, 16 piir; kõik läbivad `CheckModel`-i | ✔ |
| **Config → All** järjekord (pingid, puhvrid, rada, keskladu – igaüks üks kord) | ✔ |
| **Kontroll** – näidismudel korras; katkine silmus annab vea koos lahtriga; pingi / puhvri / lahtri tee → lahter | ✔ |
| **Pooleli mudel** – pingi kustutamise järel on fail laaditav (`ParseModelText`), puuduva operatsiooni viga annab `Enumerate` | ✔ |
| **Brauseris** (käsitsi), EGA ja kaasaegne: Config → All (MT1 → MT2 → BUF1, objekt esile tõstetud, vorm ei kata), vigane väärtus → teade välja juures, Config → Choose raja lahtril koos lõigu pikkusega, detail → marsruudid → marsruut (+ op), Model data, kontrolli nimekiri (infureal punane arv), Undo pärast kustutamist, Simulate pärast redigeerimist; konsoolis vigu pole | ✔ |

**Leid.** Esimese versiooniga muutus mudel pärast pingi kustutamist **laadimatuks**: `CheckModel` nõudis, et iga marsruudi operatsiooni teeks mõni pink, ja salvestatud faili ei saanud enam avada. Parandus: see on andmete kooskõla, mitte faili struktuur – kontroll jäi ainult `Enumerate`-i (seal oli see juba olemas „joonisel olevate pinkide“ kohta). Test `model.test.js` muudeti vastavalt.

**Leid.** Kõrge vorm (rada koos lõigu pikkusega) kattis EGA-s valitud lahtri. Parandus: vorm valib koha (all või üleval), mis katab objekti kõige vähem.

**Mida see EI kontrolli:** vormide joonistust automaatselt (kontrolliti silmaga); diskreetseid radu ja konnektoreid (redaktor lubab need joonistada, Simulate annab etapi 7 teate).


---

# Etapp 7a: rajavõrgu graaf (mitu rada, konnektorid, avatud konveier)

Uus loogika (DISAIN.md osa 2.3): `Enumerate` teeb igast raja numbrist silmuse või avatud konveieri, konnektorid seovad radu, `StationPaths` annab lühima tee jaamast jaama, `Depart` broneerib tee konnektorid koos sihtkohaga. Testid: [test/network.test.js](test/network.test.js), redaktor [test/editor.test.js](test/editor.test.js).

Enne täisteostust kontrolliti simulaatorit (stsenaariumid kirjutatud joonisena, invariandid igal sekundil), alles siis tehti animaator ja redaktor.

| Test | Tulemus |
|---|---|
| **Võrdlus prototüübiga** – A ja C (üks silmus) | aruanded identsed nagu varem: ühe silmuse korral on tee pikkus sama mis vana kaugus konveieri suunas ✔ |
| **G1** kaks silmust + konnektor, üks detail, üks alus kummalgi rajal | tsükliaeg **625 s** – täpselt käsitsi arvutatud (arvutus testi kommentaaris), 10 laadimist, konnektoris 2 ülekannet ✔ |
| **H1** avatud konveier, kaks pinki järjest, üks alus | tsükliaeg **683 s** – täpselt käsitsi arvutatud ✔ |
| **G** täiskoormusel (3 alust rajal) 8 h | 11,1 tk/h (pink: 3600 / 320 = 11,25), pink 100 %, iga detail ületab konnektori 2 korda ✔ |
| **H** täiskoormusel 8 h | 11,0 tk/h (MT1 pudelikael 100 %, MT2 68 %); koormaga alus ei jõua kunagi raja lõppu (invariant igal sekundil) ✔ |
| **G2** avatud sisendkonveier lõpeb konnektoris, edasi silmus | konnektori jaam otsaikooni keskel (250 cm), 4 h ilma ummikuta, pink 99 % ✔ |
| **S** (stress) kaks silmust, 3 pinki, ristmarsruudid, puhvrid 1 koht, `Kl` 0,95, 5 seemet | 8 h ilma lahendamatu ummikuta, parkimisi 1, 5,9–6,1 tk/h; korratav ✔ |
| **Invariantide kontroll** – meelega viga: detaili sõidu lõpp viidi olematusse jaama | „koormaga alus läbis avatud konveieri lõpu“ tabati kohe ✔ |
| **Andmekontroll** – konnektori üks külg vaba, konnektor ühendab raja iseendaga, kaks rada puutuvad ilma konnektorita, järgmise operatsiooni pink vastuvoolu, SysOut vastuvoolu, `EdgeLengths` ühelgi rajal | kõik annavad vea ✔ |
| **Sild** (`CrossOver`) – kaheksakujuline silmus läbib silda kaks korda risti (pikkus 6 kaart + 4 sirget + 2 × sild), 2 h ilma ummikuta; teine rada ristub H-ga sillal – H1 tsükliaeg jääb **683 s**; sama koht ristmikuna (`Cruise`) on pideval rajal endiselt viga | ✔ |
| **Animaator** – iga raja jaam ekraanil oma ikooni keskel (ka konnektori jaam raja otsas); avatud konveieril pidev joon algusest lõpuni | ✔ |
| **Redaktor, sild** – teise raja sirgest risti üle → sild (`N` W–E, `N2` N–S); naabri kustutamine silda ei muuda; raja kustutamisel jääb teise raja sirge; ristmik ↔ sild paletist; `CheckModel` nõuab `N2` ainult sillal | ✔ |
| **Redaktor** – G2 tühjast ruudustikust: rada otsast konnektorisse, konnektorist silmusele (tekib hargnemine), punktiir hargnemisest konnektorini; kontroll korras ja simulatsioon käib | ✔ |
| **Brauseris** (käsitsi): S EGA-s (kaks silmust, konnektori broneering, rada värvub seistes eraldi, kokkuvõttes „CON1: ülekandeid“), G2 kaasaegses (avatud konveier, alus seisab otsaikooni keskel konnektori ees, Event List), Layout-is „kontroll korras“; kaheksa silla ja paleti uue ikooniga mõlemas välimuses; konsoolis vigu pole | ✔ |

Puhvri mahu ja konnektori mõju stsenaariumis S (seeme 1):

| Puhvri maht | Valmis 8 h | Konnektor hõivatud | sellest ainult broneering (detail alles teel) |
|---|---|---|---|
| 1 | 49 | 30 % | 23 % |
| 2 | 86 | 55 % | 43 % |
| 3 | 107 | 71 % | 55 % |

## Leiud

1. **Katkine silmus on nüüd avatud konveier.** Originaali viga 1 („topoloogia pole suletud“) ei saa enam tähendada lihtsalt „rada katkeb“, sest avatud konveier on lubatud. Kui katkestus on kogemata, jääb osa objekte vastuvoolu ja kättesaadavuse kontroll annab vea; teates on konveieri otsad („konveier … on avatud: algus (5, 3), lõpp (7, 3)“). Test „Kontroll 1“ muudeti vastavalt.
2. **Konnektor broneeritakse kogu tee ajaks.** Nii ei teki konnektorites ringootamist ja avatud konveieri koormaga alus ei pea lõpust mööda sõitma. Hind: ~¾ konnektori hõivatusest on broneering ajal, mil detail alles ootab alust või sõidab (tabel). Testides polnud see pudelikael (S-is piirasid ühekohalised puhvrid), aga suurel koormusel võib olla. Võimalik hilisem parandus: silmusel broneerida konnektor alles lähenedes (alus võib ringi teha) või anda konnektorile mahutavus.
3. **Avatud konveier ilma tagasiteeta** (alused lõpust otse algusesse) töötab sama `MinuteMan`-iga, mis silmus – muudatust polnud vaja. Ohutuse tagab Planner (ainult allavoolu); invariant kontrollib seda igal sekundil.
4. **Kättesaadavus tuleb kontrollida kõigist võimalikest kohtadest**, mitte ainult FromCS-ist: kui operatsiooni teeb mitu pinki, võib detail jõuda pinki, kust järgmise operatsiooni pinki ei saa. `CheckReachability` käib marsruudi läbi kõigi võimalike kohtadega (ja kesklao korral ka FromCS-iga, sest pargitud detail tuleb sealt tagasi).

**Mida see EI kontrolli:** diskreetseid radu (etapp 7b), mitut detaili alusel (7c), konnektori mahutavust üle 1.

## Parandus: puhvri suund

**Leid** (kasutaja tähelepanek katses): suunaga puhvri kaudu liikusid detailid kahes suunas. Põhjuseid oli kaks:

1. Originaalis on puhvri liik **liikumissuund joonisel** (joon. 5.4: `InBuf` üles ▲, `OutBuf` alla ▼) ja redaktor joonistab nii, aga `LinkMachines` luges seda rolliks pingi suhtes („sissetulev“ / „väljaminev“). Tavalises paigutuses (pink raja kohal) need kattuvad, läbival pingil mitte: `MachToolThruDown` nõudis pingi kohale `InBuf`-i ▲, kuigi detailid liiguvad sealt alla, ja keelas õige `OutBuf`-i ▼.
2. Ummiku lahendus pargis ka sissetuleva detaili – see saadeti ühesuunalisest puhvrist tagasi rajale.

**Parandus**: suund tuleb puhvri kohast pingi suhtes (`BUFFER_FLOW`, `RoleFlow`, DISAIN.md 2.1); ühesuunalisest puhvrist pargitakse ainult väljaminevaid detaile; invariant „ühesuunalisest puhvrist saadetakse sissetulev detail tagasi“. Testid ([test/network.test.js](test/network.test.js), „Puhvri suund“):

| Test | Tulemus |
|---|---|
| `ThruDown`: ▼ + ▼ lubatud, ka kahesuunalised; ▲ pingi kohal või all → viga „siin liiguvad detailid alla“ | ✔ |
| `ThruUp`: ▲ + ▲ lubatud, ▼ → viga „siin liiguvad detailid üles“ | ✔ |
| Läbivad pingid, 8 h: ülemistes puhvrites ainult sissetulevad, alumistes ainult väljaminevad detailid | ✔ |
| Ristmarsruudid ühekohaliste ühesuunaliste puhvritega: ummik on lahendamatu (0 parkimist), teade „ühesuunalisest puhvrist ei saa sissetulevat detaili tagasi saata“; kahesuunaliste puhvritega lahendatakse parkimisega | ✔ |
| Varasemad testid (näidismudel, A, C, G, H, S) – tulemused samad (kasutavad `InOutBuf`-i / `TurnBuf`-i või pinki raja kohal) | ✔ |

**Järeldus struktuuri kohta**: ristmarsruutide ja ühekohaliste **eraldi** sisse- ja väljaminevate puhvritega (läbiv pink) ei piisa ummiku vältimisest (`ReserveNextBeforeStart`): kumbki sissetulev detail ootab teise pingi sissetulevat kohta. Kahesuunaliste puhvritega pargiti seetõttu palju (5 seemet: 14–36 parkimist 19–49 valmis detaili kohta, kahel seemnel lõpuks ummik); ühesuunalistega peatub simulatsioon kohe. Tugevam vältimine (nt sissetuleva koha broneerimine alles siis, kui detaili järgmise pingi koht on samuti saadaval) on võimalik hilisem täiendus.


---

# Etapp 7b: diskreetsed rajad (AGV-d)

## Paralleelsed konnektorid (7a ootel töö)

**Leid** (7a): `Depart` kasutas alati `TransportPaths`-i ühte teed. Kui sama kahe raja vahel oli mitu konnektorit ja tee konnektor oli kinni, jäi detail ootama, kuigi kõrvalkonnektor oli vaba.

**Parandus**: `Depart` arvutab tee teele minnes uuesti (`FreePath` → `ShortestPaths` kinniste konnektoriteta). Testid ([test/network.test.js](test/network.test.js), „P“): kaks silmust, kaks paralleelset konnektorit, mõlema kaudu sama pikk tee.

| Test | Tulemus |
|---|---|
| Kinnise konnektori asemel leitakse teine, sama pikk tee; mõlemad kinni → teed pole | ✔ |
| 8 h täiskoormusel (3 alust kummalgi rajal) kasutatakse mõlemat konnektorit, iga detail ületab 2 korda; varasemad testid (G, G2, S) samad | ✔ |

Mõju (seeme 1, pink 120 s, 8 h):

| Puhvri maht | Kaks konnektorit: valmis / pink | Üks konnektor: valmis / pink |
|---|---|---|
| 1 | 117 / 57 % | 80 / 39 % |
| 2 | 204 / 100 % | 137 / 67 % |
| 3 | 204 / 100 % | 137 / 68 % |

Ühe konnektoriga oli konnektor pudelikael (see on 7a leid 2: konnektor on broneeritud kogu tee ajaks); teine konnektor kaotab selle. Broneerimine alles lähenedes jääb hilisemaks.

## Diskreetne rada (AGV-d)

Uus loogika: [DISAIN.md](DISAIN.md) osa 11. Testid: [test/agv.test.js](test/agv.test.js). Kõik simulatsioonid kontrollivad invariante igal sekundil, nende hulgas uued (`CheckCarts`): igas tsoonis kõige rohkem üks käru ja käru on ainult enda broneeritud tsoonis; broneeritud tsoonid on käru kohal või tema teel; ühesuunalist lõiku läbitakse õiges suunas; koormaga käru sõidab detaili sõidu lõppjaama poole.

Enne täisteostust kontrolliti simulaatorit; alles siis tehti animaator ja redaktor.

### Käsitsi arvutatud ajad

| Test | Tulemus |
|---|---|
| **I1** üks AGV joonel (FromCS, BUF1, SysOut; 50 cm/s, laadimine 10 s), üks detail | tsükliaeg **371 s** – täpselt käsitsi arvutatud (arvutus testi kommentaaris): tühisõit 2 s, 6 laadimist, koormaga 8 s ✔ |
| **E1** kaks käru vastassuunas, kaks haru hargnemiste vahel (lühem 457 cm, pikem 657 cm) | teine käru teeb kohe ümbersõidu pikemat haru mööda; kohal **t=7** ja **t=9** – täpselt sõiduajad, keegi ei oota, `Collision` 0 ✔ |
| **E2** kaks käru vastassuunas joonel, hargnemisest kõrvalharu jaama | mõlemad jõuavad hargnemise ette (t=2), ring → `Collision` → käru 1 läheb kõrvalharule; kohal **t=5** ja **t=7** – nagu käsitsi ✔ |
| **E3** sama joon ilma kõrvalharuta | ring → `Collision` → ümbersõitu ega kõrvalepõiget pole → simulatsioon peatub: „ootavad kärud üksteist (1, 2)“ ✔ |
| **E4** möödasõidurada: pikk üherealine osa (1200 cm) – kaks haru – lühike osa | kahesuunaliste harudega (ümbersõit hargnemisel) ja ühesuunalistega (vastassuunalised nooled) sama: käru 2 ootab haru lõpus, kuni käru 1 on hargnemises; kohal **t=18** ja **t=24** – nagu käsitsi, `Collision` 0 ✔ |

### Koormusega stsenaariumid (8 h, invariandid igal sekundil)

| Test | Tulemus |
|---|---|
| **F** ristmik (`Cruise`), neli haru, igaühe otsas jaam – iga sõit läbib ristmikku; 1–3 käru, 5 seemet | ilma ummikuta, ristmikul korraga üks käru (invariant), suurim ootamine 32–40 s; korratav ✔ |
| **I2** kaks käru üherealisel joonel (transport on pudelikael) | ilma ummikuta; teine käru on varuks – valmis sama palju kui ühega (513) ✔ |
| **R** linnavõrk: kahesuunaline ringtee + põiktee, 3 pinki, ristmarsruudid, puhvrid 1 koht, keskladu (nagu 7a S); 1–4 käru, 5 seemet | ilma lahendamatu ummikuta, 58–60 valmis (pinkide ja puhvrite piir), parkimisi 1; korratav ✔ |
| **M** segavõrk: pidev silmus (FromCS, SysOut) – konnektor – AGV-joon (MT1, MT2) | 115 valmis, iga detail läbib konnektorit kaks korda (232 ülekannet) ✔ |
| **N** näidismudel diskreetse rajana, **ühesuunaline ring** (nool igal lõigul) | 1–5 käru (5 käru 5 sõlmel) ilma ummikuta ja ilma `Collision`-ita, 79–85 valmis ✔ |
| **N** näidismudel nagu failis (üks nool – üks ühesuunaline lõik, muu kahesuunaline, möödumiskohti pole) | 1–2 käru: 83 valmis (pidevana 84); 3 käru: ummik ~40 min pärast, selge teade ✔ (vt leid 6) |
| **P** paralleelsed konnektorid, **G, G2, H, S, A, C** jm – pidevad rajad pärast teede ajakaalu | tulemused samad ✔ |
| **Invariantide kontroll** – meelega vead: tsoon ilma broneeringuta, kaks käru ühes tsoonis, käru vastu ühesuunalist lõiku | kõik tabati kohe ✔ |
| **Andmekontroll** – vastuolulised nooled samal lõigul, rada kahes tükis, kärusid rohkem kui sõlmi, ühesuunaline lõik teeb pingi kättesaamatuks | viga ✔ |

**Näidis-AGV** (`models/agv.fms.json`, File → Load): ühesuunaline ringtee päripäeva (nool igal lõigul), kahesuunaline põiktee keskel, parkimisharu vasakul; 3 pinki, FromCS, ToCS, SysOut; 3 käru, 25 cm/s. 1–4 käru × 5 seemet 8 h: ilma ummikuta, 0 `Collision`-it, suurim ootamine < 40 s. Valmis (seeme 1): 1 käru 107, 2 käru 132, 3 käru 139, 4 käru 140 – siis on pudelikael MT2 (~90 %).

Kärude arvu mõju, kui transport on pudelikael (**F**, seeme 1):

| Kärusid | Valmis 8 h | Pingid MT1 / MT2 | Käru keskmiselt: tühi / koormaga / laadib / ootab / vaba |
|---|---|---|---|
| 1 | 196 | 54 % / 48 % | 17 / 41 / 41 / 0 / 1 % |
| 2 | 248 | 69 % / 60 % | 13 / 26 / 26 / 3 / 33 % |
| 3 | 251 | 69 % / 62 % | 13 / 18 / 18 / 5 / 47 % |

Teine käru annab +27 %, kolmas peaaegu mitte midagi: kõik sõidud läbivad sama ristmikku ja harud on üherealised (iga haru on korraga ühe käru käes) – pudelikael on rajavõrk, mitte kärud.

### Leiud

1. **Plokk koos lõpusõlmega takistas möödumist** (ettepaneku arutelus): kui käru ootab ainult sõlmes, ei saa möödasõiduraja harul oodata. Plokk lõpeb nüüd hargnemise ees ja käru ootab lõigu lõpus (E4).
2. **Teine käru üherealisel joonel vähendas läbilaskevõimet** (378 vs 513, −26 %, 378 `Collision`-it): vaba käru seisis teise käru sihtjaamas, sai töö teisel pool teda ja pidi mööda pääsema. Parandus `FindPal`-is: eelistatud on käru, kelle teel pole teist käru, ja muidu ootab soov kuni 30 s (`REQUEST_PATIENCE`) – nüüd 513 ja 0 `Collision`-it.
3. **Näiline ummik** (R, 4 käru): `CollisionProc` pidas ümbersõidu takistuseks ka ringist väljas olevaid kärusid (liikuv käru, vaba käru hargnemises). Parandus: arvesse lähevad ainult ringi kärude tsoonid; vaba käru ei jää seisma hargnemisse.
4. **Vabade kärude ahel**: koormaga käru ootas vaba käru oma sihtjaamas, kelle ainsa väljapääsu sulges teine vaba käru – ringi polnud, ootamine kestis lõputult (25 000 s). Parandus: kõrvale mineva vaba käru teed takistavad ainult seisvad (ootavad, laadivad) kärud; teised vabad kärud lükatakse järgmisel sekundil edasi; kõrvale saamata vaba käru on ootegraafis ootaja (tema väljapääsude hoidjate järel) – nii leitakse ka „tühi käru taskus“ ring.
5. **Ühesuunaline ring jäi tihedalt kinni** (4 käru 5 sõlmel): plokk nõudis koos sõlmega järgmist lõiku, nii et kärud ei saanud tühja sõlme oodata. Ühesuunalise lõigu ees on nüüd plokk ainult sõlm; ühesuunalise lõigu lõpus võib oodata ka siis, kui järgmine sõlm on tee lõpp. Tulemus: 5 käru 5 sõlmel töötab.
6. **Lõputu ringlemine** (näidismudel, 3 käru, kahesuunaline ring): igal sekundil `Collision` ja ümbersõit, mis ei aidanud (26 599 korda 8 h jooksul). Parandus: kui ring (mõne samaga kärudest) kordub kohe, ümbersõitu ei proovita; 10 korda järjest → ummik ja selge teade. **Järeldus struktuuri kohta**: kahesuunalisel ringil, kus pole möödumiskohti, ei leia kohalikud reeglid 3 käru korral lahendust, mis vajaks mitme sammu plaani – selline paigutus sobib kuni kahele kärule; suunanooled (ühesuunaline ring) või möödasõidurajad lahendavad selle.

### Animaator ja redaktor

| Test | Tulemus |
|---|---|
| **Lõigu geomeetria** (E4, F, R, M) – lõigu otsad on sõlmede punktides, 400 punkti lõigul ilma hüpeteta; jaam hargnemisikooni keskel | ✔ |
| **Sujuv liikumine** – R 1 h sammhaaval: käru punkt sekundi sees ei hüppa (ka sõlme kaudu ja ümber pöörates), lõpp on käru tegelik koht; aruanne sama mis `SimRun`-iga | ✔ |
| **Redaktor** – E4 tühjast ruudustikust (kolm lohistamist, objektid, punktiirid, kaks noolt): samad lahtrid kui testis; pideva rajana viga (haru), diskreetsena korras; simulatsioon käib; metrokaart raja otsa lõigule (`SegmentCells` = 2 ikooni) annab sama lõigu pikkuse `Enumerate`-s | ✔ |
| **Brauseris** (käsitsi): EGA – R, E4 (möödasõidurada: harude nooled, ootav käru pruuni raamiga haru lõpus, raja-harud pideva joonena), M (konveier + konnektor + AGV, detail konnektorist kärule), kokkuvõte (AGV kahel real); kaasaegne – F (broneeritud plokk: ristmik ja haru katkendjoone ja ringidega, ootavad kärud oranži raamiga, olek klapib simulaatoriga), redaktor (F, „kontroll korras“), lohistades uus parkimisharu ristmiku harust → pidev joon, kontroll korras, 8 h max: 250 valmis, 0 `Collision`-it; konsoolis vigu pole | ✔ |

**Leid** (brauseris): hargnemise haru joonistati alati punktiirina – diskreetse raja raja-haru nägi välja nagu punktiirühendus. Parandus: `BranchIsTrack` (haru naaber on sama raja rajaikoon → pidev joon). **Leid**: EGA-s jäi AGV kokkuvõtte rida ja olekurea „ootab“ ekraanist välja – kokkuvõte kahel real, olekureal ootajatega „AGV ootab 1/3“. **Leid**: diskreetse raja otsalahter on sõlm, redaktor luges selle lõigu metrokaardis terveks ikooniks – `SegmentCells` ja `MeasureGraph` nüüd kooskõlas.

**Mida see EI kontrolli:** tsoonide tükeldamist (`ZoneLength`), parkimiskohti, kärude kiirendust ja pikkust (käru on punkt), mitut detaili kärul (7c), rikkeid (8).

---

# Etapp 7c: mitu detaili alusel / kärul (`PlacesPerCart > 1`)

Uus loogika: [DISAIN.md](DISAIN.md) osa 16 – kohad alusel (`Places`, `ReservedWPs`), jaamas enne mahalaadimised ja siis pealelaadimised (`PalletAction`), käru peatuste nimekiri (`StopList`) ja soov hõivatud kärule odavaima lisamisega (`CartInsertion`). Testid: [test/places.test.js](test/places.test.js), koormusega stsenaariumid ka [test/agv.test.js](test/agv.test.js), [test/network.test.js](test/network.test.js), [test/sim.test.js](test/sim.test.js), animaator [test/anima.test.js](test/anima.test.js).

Enne täisteostust kontrolliti simulaatorit (invariandid igal sekundil, uued: `CheckPallet` ja käru peatuste nimekiri `CheckCarts`-is). Alles siis tehti animaator.

## `PlacesPerCart = 1` – midagi ei muutunud

Kõigi testide (103 simulatsiooni) aruanded (kogu `SimReport`, ka iga valmis detaili ajad) räsiti enne ja pärast muudatust: **identsed**. Seega on 7a/7b tulemused ja prototüübi võrdlus endised.

## Käsitsi arvutatud ajad

| Test | Tulemus |
|---|---|
| **K1** avatud konveier H, alusel 2 kohta, 2 detaili (`Kl` 0,2) | FromCS-is üks peatus ja kaks pealelaadimist, BUF1-s kaks mahalaadimist; hiljem BUF1-s samas peatuses maha ja peale. Valmis **658 s** ja **988 s** – täpselt käsitsi arvutatud (arvutus testi kommentaaris) ✔ |
| **K2** AGV joon I, kärul 2 kohta, 2 detaili | t=1 saab vaba käru WP0, sama käru saab ka WP1 (`CartInsertion`, sõiduaeg ei muutu); FromCS-is kaks pealelaadimist, BUF1-s kaks mahalaadimist. Valmis **381 s** ja **701 s** – täpselt käsitsi arvutatud ✔ |
| **K** `PlacesPerCart = 1` | H1 **683 s**, I1 **371 s** nagu varem ✔ |
| **Invariantide kontroll** – meelega vead: kolmas koht kahekohalisel kärul, detaili mahalaadimine kustutatud käru nimekirjast, kohad alusel vahetatud | kõik tabati kohe ✔ |

## Koormusega stsenaariumid (8 h)

20 stsenaariumi (pidevad A, C, näidis-PTS, G, H, S, G2, P; diskreetsed F 1–3 käru, R 2–3 käru, M, N 2 käru, N ühesuunaline 3 käru, Näidis-AGV 1–3 käru, I2) × kohti 1 / 2 / 3 × 5 seemet = 300 simulatsiooni: **ühtegi ummikut ega invariandi viga** (invariandid igal sekundil seemnel 1). Kohtade arv ei suurendanud `Collision`-eid ega suurimat ootamist.

Valmis 8 h / keskmine tsükliaeg / keskmine WIP (seeme 1, lõplik `Kl`: `Ntm` = aluste arv – leid 1):

| Stsenaarium | 1 koht | 2 kohta | 3 kohta | Kogumissõite (2 kohta) |
|---|---|---|---|---|
| A (üks pink) | 89 / 1883 s / 6 | 89 / 1878 s / 6 | 89 / 1878 s / 6 | 1 |
| H (avatud, 3 alust) | 88 / 2490 s / 8 | 88 / 2491 s / 8 | 88 / 2491 s / 8 | 1 |
| S (kaks silmust, ristmarsruudid) | 49 / 6117 s / 13 | 49 / 5968 s / 13 | 49 / 5968 s / 13 | 20 + 1 |
| näidis-PTS | 84 / 3663 s / 12 | 84 / 3663 s / 12 | 84 / 3663 s / 12 | 7 |
| F (ristmik, 2 käru) | 248 / 799 s / 7 | 249 / 797 s / 7 | 249 / 797 s / 7 | 3 |
| R (linnavõrk, 3 käru) | 60 / 3858 s / 9 | 61 / 3757 s / 9 | 61 / 3760 s / 9 | 21 |
| Näidis-AGV, 1 käru | 107 / 2960 s / 12 | **115** / 2775 s / 12 | **115** / 2779 s / 12 | 72 |
| Näidis-AGV, 3 käru | 138 / 2524 s / 13 | 140 / 2487 s / 13 | 140 / 2485 s / 13 | 36 |
| I2 (üks käru, transport pudelikael) | 513 / 224 s / 4 | **529** / 217 s / 4 | **552** / 208 s / 4 | 531 |

Hõivatud kärule anti soov (`CartInsertion`) sageli **teises jaamas** kui tema järgmine peatus (2 kohta: Näidis-AGV 1 käruga 63 korda, R 19, N 16, I2 529) – kogumissõit ei ole ainult „samast jaamast kaks“.

## Leiud

1. **`Kl` lugemine kohtade järgi tõstis tsükliaega** **[U]**. Originaali valemis on `Ntm` „kohtade arv transpordil“ (`Carts × PlacesPerCart`). Mitme kohaga tõi Planner süsteemi rohkem detaile, aga need ootasid FromCS-is – **tsükliaeg kasvas**, läbilaskevõime mitte; pideval konveieril oli kogumissõite vähe (A, H, G, P: 0–1). Originaali valemiga (seeme 1):

   | Stsenaarium | 1 koht | 2 kohta | 3 kohta |
   |---|---|---|---|
   | A | 89 / 1883 s / 6 | 89 / 3059 s / 10 | 89 / 3907 s / 13 |
   | S | 49 / 6117 s / 13 | 48 / 7916 s / 19 | 46 / 8218 s / 24 |
   | näidis-PTS | 84 / 3663 s / 12 | 85 / 4852 s / 17 | 88 / 5858 s / 23 |
   | R, 3 käru | 60 / 3858 s / 9 | 59 / 4967 s / 12 | 59 / 5776 s / 15 |
   | Näidis-AGV, 1 käru | 107 / 2960 s / 12 | 115 / 2775 s / 12 | 116 / 2972 s / 13 |
   | I2 | 513 / 224 s / 4 | 529 / 271 s / 5 | 552 / 312 s / 6 |

   **Otsus (kasutaja):** `Ntm` = aluste / kärude arv, kohtade arvust sõltumata. Siis jäävad WIP ja tsükliaeg samaks (või lühenevad) ja kogumissõidu kasu jääb alles (tabel ülal). `PlacesPerCart = 1` korral on valem sama mis enne. Test „K: Kl ei loe kohti alusel“ (H, 3 alust: WIP 8 / 8 / 8, valmis 88 / 88 / 88). Pärast muudatust uuesti 300 simulatsiooni (20 stsenaariumi × 1/2/3 kohta × 5 seemet): ummikuid ega vigu pole.
2. **Kogumissõit aitab, kui transport on pudelikael** (I2 +3 % / +8 %, Näidis-AGV ühe käruga +7 %), mitte rohkem: laadimisaeg on detaili kohta (iga detail 4 × `LoadTime`), ühiseks saab ainult sõit. Mitu kärul olevat detaili kasvatab ka nende transpordiaega (ootavad teiste laadimisi).
3. **Vabad kohad olid EGA-s nähtamatud** (brauseris): kontuur `SlotFree` oli sama värvi kui alus. Uus roll `PalletPlace` (EGA must, kaasaegses tumedam hall).

## Animaator ja redaktor

| Test | Tulemus |
|---|---|
| **Kohtade paigutus** – 1, 2, 3 kohta reas, 4 ja enam 2 × 2; kohad ei kattu ja on aluse sees; üks koht nagu enne (aluse keskel) | ✔ |
| **Näidis-PTS kahe kohaga** 2 h sammhaaval: detail on oma kohas, mahalaadimine algab detaili kohast, pealelaadimine läheb vabasse kohta; alusel oli kaks detaili; aruanne sama mis `SimRun`-iga | ✔ |
| **Brauseris** (käsitsi): EGA – M (konveier + AGV, 2 kohta: olekurida kahel real), Näidis-AGV 3 kohaga (vabad kohad mustad, detail oma kohas), S 6 kohaga (2 × 2 ja „1/6“, olekurida kahel real); kaasaegne – Näidis-AGV (broneeritud koht katkendjoonega, aluse raam sinine), S (arv aluse kohal, juhtriba tekst lühendatud „..“); kokkuvõttes rida „kohti 3: keskmiselt 0,2 detaili, kuni 3, kogumissõite 5“; redaktor (Edit → Check): vigu 0, hoiatus 6 arvestab kohti; konsoolis vigu pole | ✔ |
| **EGA olekurida** (7b ootel töö 4): kui radade tekst kõige pikemal kujul ei mahu, on rajad teisel real (rida ei hüppa), vajadusel lühendatud | ✔ |

**Mida see EI kontrolli:** mitme sammu planeerimist (kahesuunaline ring 3+ käruga – 7b leid 6), parkimiskohti, `ZoneLength`, `Dispatch`-valikut, konnektori broneerimist alles lähenedes (7a leid 2), mitut detaili pingis, kärul olevate detailide tähtaegu (lisamise piir on ainult sõiduaja kasv), rikkeid (8).

---

# Etapp 8: rikked ja juhuslikkus

Uus loogika: [DISAIN.md](DISAIN.md) osa 17. Tööpingi rike (`Crash`) töötlemise ajal, remont (`Repair`), praak läheb `SysOut`-i ja kestuse jaotused (`Sim.Distribution`). Testid on [test/crash.test.js](test/crash.test.js) (R0–R9), animaatori test [test/anima.test.js](test/anima.test.js) („8: rikked“).

Enne animaatorit ja redaktorit kontrolliti simulaatorit. Invariante kontrolliti igal sekundil; uued on detailide arv koos praagiga, pingi olek ↔ täpselt üks sündmus, rikkes pingis remonti ootav praak ja et praak ei lähe kesklattu.

## Ilma riketeta – midagi ei muutunud

Kui `CrashMean` = 0 või väli puudub, ei võeta rikete juhuarvu ja põhijada (`Random`) ei muutu. Näidis-PTS ilma riketeta ja `CrashMean: 0` (remondi väljad täidetud, `Distribution: 'Uniform'`) annavad identse aruande (R0). Kõik varasemad testid jäid roheliseks. Ainus muutus tuli leiust 1.

## Käsitsi arvutatud ajad

Avatud konveier H (nagu H1: 900 cm, 20 cm/s, üks alus, laadimine 10 s). Rikkeaeg on testis ette antud (`Options.CrashAfter`). Arvutus on testi kommentaaris.

| Test | Tulemus |
|---|---|
| **R1** MT1 läheb rikki pärast 100 s töötlemist, remont 120 s | Rike t=148, remont läbi t=268, praak puhvris t=278. Alus jõuab BUF1-sse t=308 (iga 45 s järel), on SysOut-is t=338 ja maha laaditakse t=348. t=347 on praak veel rajal, t=348 `Scrapped` = 1, valmis 0. MT1: `DOWN` 120 s, `PROCESSING` 100 s, operatsioone 0. MT2 praaki ei saanud (BUF2 broneering vabanes rikke ajal) ✔ |
| **R2** jätk: pink töötab pärast remonti | Järgmine detail WP1 tuli t=348 ja oli valmis t=**1038** (tsükliaeg 690 s, töötlemine 500 s), täpselt käsitsi arvutatud ✔ |
| **R3** rike teises pingis (MT2 pärast 50 s, remont 60 s) | Rike t=488, remont läbi t=548, alus BUF2-s t=563, praak lahkus t=**593** (t=592 veel mitte). MT1 operatsioone 1 (tehtud töö läks praagiga kaotsi), MT2 `DOWN` 60 s, `PROCESSING` 50 s ✔ |

## Statistiline kontroll

| Test | Tulemus |
|---|---|
| **R4** H, 3 alust, 200 h, MT1 `CrashMean` 1500 / remont 200, MT2 1000 / 100 | Rike on Poissoni protsess töötlemisajas, seega oodatud rikete arv = töötlemisaeg / `CrashMean`. MT1: töötlemist 590 981 s, oodatud 394, tegelikult **411** (σ ≈ 20). MT2: oodatud 320, tegelikult **328**. `DOWN` = rikked × remont täpselt (82 200 s ja 32 800 s). Sisse 2196 = valmis 1449 + praak 739 + süsteemis 8 ✔ |
| **R5** korratavus riketega (remont ± 100, operatsioonid ± 50) | Sama seeme annab sama tulemuse, teine seeme erineva ✔ |
| **R7** jaotused: H, 150 h, operatsioon 300 ± 90 s, ~1690 valimit | **Uniform**: keskmine 299,1, dispersioon 2673 (teooria Dev²/3 = 2700), vahemik 210…390. **Triangular**: 299,3, dispersioon 1335 (Dev²/6 = 1350), 214…384. **Normal**: 301,7, dispersioon 7740 (0,9733·Dev² = 7884), 36…548 (± 3σ) ✔ |

## Koormusega stsenaariumid (8 h, invariandid igal sekundil, 5 seemet)

Igal pingil `CrashMean` 3600 s või 1200 s, remont 600 ± 200 s. Keskmine 5 seemne peale:

| Stsenaarium | Rikkeid | Valmis | Praak | Tsükliaeg | Rikkes | Ummikuid |
|---|---|---|---|---|---|---|
| Näidis-PTS ilma riketeta | 0 | 85,0 | 0 | 3620 s | 0 % | 0 |
| Näidis-PTS, 3600 s | 8,0 | 71,0 | 7,8 | 3919 s | 8,5 % | 0 |
| Näidis-PTS, 1200 s | 19,4 | 55,0 | 19,2 | 4081 s | 20,2 % | 0 |
| Näidis-AGV ilma riketeta | 0 | 138,8 | 0 | 2508 s | 0 % | 0 |
| Näidis-AGV, 3600 s | 8,0 | 120,4 | 7,8 | 2663 s | 5,5 % | 0 |
| Näidis-AGV, 1200 s | 19,0 | 98,0 | 18,8 | 2936 s | 13,1 % | 0 |

**C (ristmarsruudid, 1-kohalised puhvrid, prototüübi stsenaarium)**, 20 seemet: ilma riketeta 0 ummikut, keskmiselt 3 parkimist, valmis 48,3. Riketega (`CrashMean` 1800, remont 300 ± 100) tuli 1 ummik (seeme 5, t=21570), keskmiselt 2,35 parkimist ja valmis 36,6. Seemne 5 ummik on tõeline, mitte valehäire: mõlemad pingid on vabad, kummaski puhvris on sissetulev detail, mis ootab teise pingi kohta, ja keskladu on täis (18 valmis + 2 pargitud = 20). Parkida pole kuhugi. See on sama olukord nagu C0: struktuur ei sobi koormusele. Rikkes pingi puhvrit ei loetud ummikuks üheski jooksus.

Jaotus näidis-PTS-is (ilma riketeta, seeme 1): Uniform 84 valmis / 3663 s, Triangular 84 / 3682 s, Normal 85 / 3645 s.

## Leiud

1. **Alus sõitis jaamast mööda** (7a/7c viga, prototüübis sama) **[U]**. Kui konveier peatus ühe aluse pärast ja teine alus jõudis samal hetkel täpselt jaama (nihe 0), siis `MinuteMan` seda ei vaadanud: nihe 0 jäeti vahele, et alus ei peatuks uuesti jaamas, kus ta just oli. Avatud konveieril sõitis koormaga alus seetõttu lõpust üle – rikete testis (H, 3 alust, kõrvalekalle ± 50) murdis see invariandi, aga ka **ilma riketeta**. Suletud ringil tegi alus lisaringi. Parandus: `MarkArrivals` paneb sellistele alustele märke `ArrivedAt`, ja kui konveier uuesti liigub, peatub alus selles jaamas ka nihkega 0. Mõju:
   - käsitsi arvutatud ajad (A 440 s, G1, H1, K1 jt) ja C jäid samaks;
   - **A** (8 h, alused ja jaamad 500 cm vahedega, seega juhtub sageli): valmis 89 = 89, tsükliaeg 1882,7 → **1876,4 s**;
   - **B** (prototüübi stsenaarium, testis seda prototüübiga ei võrrelda): valmis 85 = 85, tsükliaeg 3641,8 → 3639,5 s.

   **Otsus (kasutaja):** parandus jääb. Test „A = prototüüp“ kontrollib nüüd valmis detailide arvu ja seda, et tsükliaeg on prototüübi omast kuni 1 % lühem. `proto/` jääb muutmata.
2. **Detailide arv süsteemis** (`CountWorkpiecesInSystem`) oli `Created − Completed`, seega oleks praak jäänud süsteemi ja `Kl` oleks sissetoomise peatanud. Nüüd on see `Created − Completed − Scrapped`. Sama muudeti animaatori olekureal ja SysOut-i arvus (ka praak).
3. **Rikete arv ja läbilaskevõime**: kuna rikke kell käib ainult töötlemise ajal, on rikkeid töötlemisaja kohta, mitte kalendriaja kohta. Vähem koormatud pink läheb harvemini rikki (Näidis-AGV: rikkes 5,5 % vs näidis-PTS 8,5 % sama `CrashMean`-iga).

## Animaator ja redaktor

| Test | Tulemus |
|---|---|
| **Näidis-PTS riketega** 4 h sammhaaval: rikkes pingis on igal sekundil tema praak (`WorkpiecePlaces` – koht `Machine`); aruanne on sama mis `SimRun`-iga | ✔ |
| **R9** redaktor: pingi vormi rikke väljad (`RepairDev` > `RepairMean` → viga välja juures, mudel ei muutu) ja jaotuse valik lähevad läbi `SubmitModelForm` + `CheckModel` | ✔ |
| **R8** `CheckModel`: `CrashMean` < 0, `RepairDev` > `RepairMean`, tundmatu `Distribution` → vead | ✔ |
| **Brauseris** (käsitsi, näidis-PTS: rikete vahe 600 s, remont 300 ± 60 s, kolmnurkne jaotus): EGA – MT1 punane, R-täht, praak pingis ja alusel ristiga; olekureal „rikkes 1 praak 36“ teisel real ilma hüppamata; kokkuvõttes „Rikkeid 38, praak 36 (SysOut-i)“ ja pingi real „rikkes 14 %“; pingi vorm (rikete vahe, remont ±, selgitus) ja Model data (kõrvalekalle: kolmnurkne) mahuvad. Kaasaegne – rikkes pingis spindlit pole, praak ristiga on näha, `Repair` punane kaart Event Listis, pingi vorm korras | ✔ |

**Leiud** (brauseris): pingi kokkuvõtte rida „(14×)“ ja Model data abirida ei mahtunud EGA-sse – mõlemat lühendati (rikete arv on kokkuvõtte real „Rikkeid n“). Kaasaegses välimuses kattis spindel praagi – rikkes pingis spindlit ei joonistata.

**Mida see EI kontrolli:** transpordi, puhvri ja konnektori rikkeid (originaali tabel 4.5), kvaliteedipraaki (tõenäosus operatsiooni kohta), rikkeid jõudeolekus, laadimis- ja häälestusaegade kõrvalekaldeid. 7b–7c ootel tööd jäävad: mitme sammu planeerimine, `Parking`, `ZoneLength`, `Dispatch`, konnektori broneerimine kogu tee ajaks, kaasaegse juhtriba lühendamine (nüüd ka „rikkes … praak …“).

---

# Etapp 9: aruanded

Disain: [DISAIN.md](DISAIN.md) osa 18. Menüü *Report* – Static (algne seis ja lõppseis), Dynamic (tsükliaeg ja osakaalud, tüüpide kaupa, aegrida, sündmused), Output (ekraanile / faili). Testid on [test/report.test.js](test/report.test.js) (P1–P7). Simulaator ei muutunud, seega kehtivad kõik varasemad testid (175 rohelist).

Põhimõte: aruanne ei arvuta midagi uut. Iga arv tuleb `SimReport`-ist, `Stats.Timeline`-ist või lõppseisust (`CaptureEndState` loeb `SimState`-i). Testid loevad arvud aruande tekstist tagasi ja võrdlevad neid allikaga.

## Käsitsi arvutatud

| Test | Tulemus |
|---|---|
| **P1** stsenaarium A1 (üks pink, üks detail korraga – arvutus etapist 2): ootab 0–25, peale 25–35, sõidab 35–60, puhvrisse 60–70, pinki 70–80, töötleb 80–380, puhvrisse 380–390, ootab 390–395, peale 395–405, sõidab 405–430, maha 430–440 | `Tm` 300, `Tturn` 0, `Tload` 6 × 10 = 60, `Ttrans` 25 + 25 = 50, `Twait` 25 + 5 = 30, kokku **440 s**. Simulaatori `Times` on täpselt need. Aruandes on „Tsükliaeg Tts: keskmiselt 0:07:20“ ja tabelis 300 / 68 %, 0 / 0 %, 60 / 14 %, 50 / 11 %, 30 / 7 %, kokku 440 / 100 %; „Osakaalud: töötlemine 68 %, ootamine 7 %, transport 11 %“ ✔ |

## Aruanne = allikas

| Test | Tulemus |
|---|---|
| **P2** Dynamic, näidis-PTS riketega (rikete vahe 3000 s, remont 300 ± 60), 8 h | Osakaalude summa on 1 (detaili aeg jaguneb täielikult osadeks) ja osade keskmised annavad kokku keskmise tsükliaja. Läbilaskevõime, valmis, osade sekundid ja protsendid ning tüüpide valmis arvud klapivad. Aegrida: samm 5 min, 97 rida. Igal real on aeg, süsteemis, valmis, vahemikus, pinke töös, rikkes ja puhvrites sama mis `Stats.Timeline`-is. Viimane rida on 8:00:00 ja „valmis“ = `Completed`. Vahemike summa = `Completed`. Sündmuste kokku = `EventCount`, `Crash`-ide arv = rikete arv ✔ |
| **P3** Static, sama jooks | Detailid asukoha järgi (FromCS, alustel, puhvrites, pinkides, konnektorites, kesklaos) ja tüübi järgi annavad kokku „süsteemis“. FromCS = järjekord + sisenevad. Puhvri sissetulevad + väljaminevad = kirjete arv simulaatoris. Tüübi kohta süsteemis = sisse − valmis − praak. Pinkide parameetrid tulevad mudelist, olekute osakaalud `SimReport`-ist (rakendus + jõude + rikkes = 100 %). Kesklao rida klapib `StorageCount`-iga. Rikete parameetrid, rikete ja praagi arv ning marsruudid (`treimine 240±30 → freesimine 180±20`) on õiged ✔ |
| **P7** lõppseis samm-sammult (nagu animaatoris) = `SimRun` (näidis-AGV) | `CaptureEndState` on identne ✔ |

## Saadavus ja vormistus

| Test | Tulemus |
|---|---|
| **P4** ummik (C0, ristmarsruudid ilma kesklaota) | Päises on „Simulatsioon: 0:02:00 / 8:00:00, seeme 1 – UMMIK kell 0:02:00“, järgmisel real hoiatusena „Ummiku põhjus: ringootamine …“ (murtud ridadeks). Ka Static lõppseisus on ummik ✔ |
| **P4** katkestus 10 min pärast (Esc animaatoris) | „katkestatud kell 0:10:00“; valmis detaile pole, seega tuleb teade, et tsükliaega ei saa arvutada; aegrida 11 rida (samm 60 s); Static töötab ✔ |
| **P5** mudel muutus pärast simulatsiooni | Static hoiatab ega näita lõppseisu; Dynamic hoiatab; muutmata mudelil hoiatust pole ✔ |
| **P5** teemade valik, ilma simulatsioonita | Ainult valitud teemad, järjekord alati sama. Ilma simulatsioonita on Static-us ainult algne seis ✔ |
| **P6** rea laius (näidis-PTS riketega, näidis-AGV, C0) | Kõik read ≤ 74 märki – mahuvad EGA aknasse. Tekstifailis on pealkiri, koostamise aeg ja allajoonitud teemad. Failinimi `demo-static.txt`, aegrea samm 1 h → 1 min, 24 h → 15 min ✔ |

## Brauseris

Näidis-PTS riketega (`fmss.recent`, File → Pick), no-store server:

| Kontroll | Tulemus |
|---|---|
| EGA: Report → Static enne simulatsiooni | Teemade vorm (7 märkeruutu, „Väljund: ekraanile“); aruanne 52 rida: algne seis ja „Lõppseisu pole: käivita Simulate“ ✔ |
| EGA: Simulate (max) → kokkuvõte | Viimane rida on „Täielik aruanne: nupp „Aruanne“ või menüü Report“, nupud OK ja Aruanne. Aruanne avab Static + Dynamic (232 rida) ✔ |
| EGA: kerimine | Ratas, PgDn ×9, End; olekureal ↑↓ PgUp PgDn F Esc F10; all „read 166–184 / 232“; kerimisriba liugur ✔ |
| Kaasaegne (F2 avatud aruandes) | Aken keskel, püsilaiusega kiri, osakaalude tulbad sinised, tabeli joon õige laiusega ✔ |
| F – faili | Avaneb „Aruanne faili“, nimi `demo-rike-dynamic.txt`. Allalaadimist brauseri paanis ei käivitatud; faili sisu (`ReportText`) on testitud P6-s ✔ |
| Esc | Aruanne sulgub ja animaator tuleb tagasi (pilt 8:00:00 juures) ✔ |
| Konsool | vigu pole ✔ |

## Leiud

1. **Report-menüü oli hall ka pärast mudeli laadimist**: alammenüü oli massiiv, mis ehitati käivitamisel (mudelit polnud). Nüüd on see funktsioon nagu File ja Edit.
2. **EGA-s sulasid aegrea tulbad üheks mustaks plokiks**: `█` täidab kogu 14 piksli kõrguse rea. Nüüd on märk `▄` (alumine pool, CP437) ja ridade vahele jääb vahe.
3. **Kaasaegses välimuses oli tabeli joon liiga pikk**: `─` võeti teisest fondist (laiem kui püsilaiusega kirja märk). Kaasaegses joonistatakse joon ja tulbad ristkülikutena; EGA jääb märkidega.
4. **Ummiku põhjus ei mahtunud ühele reale** (C0: „ringootamine: WP0, WP1“ olekureal). Põhjus on nüüd eraldi hoiatusena ja murtakse ridadeks.
5. **Hiire ratas** kerib nüüd sammu suuruse järgi (~100 px = 3 rida), mitte iga sündmusega 3 rida.
6. **Aegrea graafik**: esialgu näitas see detaile süsteemis, aga `Kl` hoiab selle peaaegu konstantsena (näidis-PTS: 12 terve päeva), nii et graafik oli kasutu. Nüüd näitab see valmis detaile kokku – läbilaskevõime kõver, mille alguses on soojenemine ja ummikus tasane osa.

**Mida see EI kontrolli:** päris allalaadimist brauseris (`SaveText` on sama skeem mis `SaveModel`-il) ega väga pikki nimekirju (üle 100 objekti), kuigi kerimine töötab ridade arvust sõltumata. Ootel tööd etappidest 7b–8 jäävad samaks.

---

# Etapp 10: avaldamine (versioon 1.0)

Disain: [DISAIN.md](DISAIN.md) osa 19. Sait: `/` – avaleht ja lühijuhend (`site/index.html`), `/v1/` – rakendus (kood tag'ist `v1.0`, näidismudelid `main`-ist). Kokku paneb `tools/site.sh`, veebis `.github/workflows/pages.yml`. Testid: [test/publish.test.js](test/publish.test.js) (L1–L6). Simulaator ei muutunud – kõik varasemad testid kehtivad (`npm test` 183 rohelist).

## Testid

| Test | Tulemus |
|---|---|
| **L1** `models/index.json` | 3 kirjet, kõik õiged; iga `models/*.fms.json` on nimekirjas; nimed erinevad; esimene on `demo.fms.json` (avaneb käivitamisel) ✔ |
| **L2** varunimekiri koodis (`DemoModels`) | on `index.json`-i osa ✔ |
| **L3** `ParseDemoList` | vigane JSON, objekt massiivi asemel, `../src/fms.js`, alamkaust, vale laiend, tühi nimi, `null` – jäetakse välja; nimi kärbitakse ✔ |
| **L4** iga näidis (PTS, PTS riketega, AGV) | `ParseModelText` ja `CheckModel` ilma vigadeta, `Enumerate` ilma vigadeta, 8 h invariantidega igal sammul, ummikut pole, valmis > 0 ✔ |
| **L5** riketega näidis | rikkeid ja praaki tekib ✔ |
| **L6** suhtelised teed | `index.html` → `src/fms.js`; ükski `import` / `fetch` / `new URL` moodulites ei alga `/`-ga ega protokolliga ✔ |

## Sait alamkaustas (nagu GitHub Pages)

`tools/site.sh` kokku kausta `…/site/fmss/`, no-store server, brauser aadressil `http://127.0.0.1:8010/fmss/`:

| Kontroll | Tulemus |
|---|---|
| Avaleht `/fmss/` | DOS-ekraan EGA fondiga (font laaditakse `v1/fonts/`-ist), nupp „Ava FMSS 1.0“, juhend; tume ja hele; telefoni laiusel (375 px) lehel horisontaalset kerimist pole (EGA kast kerib enda sees) ✔ |
| `/fmss/v1/` EGA | avaekraan → töölaud, laaditud Näidis-PTS ✔ |
| File → Load | 3 näidist + „Fail arvutist…“ – nimekiri tuleb `models/index.json`-ist ✔ |
| Näidis-PTS riketega, Simulate → M | 8:00:00, sisse 99, valmis 76, rikkeid 11, praak 11, 9,5 tk/h ✔ |
| Aruanne (nupp) | Static + Dynamic, 232 rida; F2 → kaasaegne, End – aegrida ja sündmused (Crash 11, Repair 11, kokku 2017) ✔ |
| Advise → Layout Chooser | „Layout Chooser tuleb versioonis 2.0.“ ✔ |
| Näidis-AGV, Simulate, N × 40 | kaasaegne: kärud, Event List; F2 → EGA: olekurida „AGV liigub 1/3“ ✔ |
| Võrk ja konsool | kõik päringud `/fmss/v1/…` 200 (moodulid, font, `index.json`, 3 mudelit); konsoolis vigu pole ✔ |

`tools/site.sh … HEAD` (kood viimasest commitist, kus nimekiri on veel koodis, mudelid tööpuust) paneb samuti kokku – nii töötab tag'i ja `main`-i segu.

## Ajaloo puhastus (proov koopias)

Skaneeringud ja `CLAUDE.md` jäävad ainult kohalikku koopiasse. Proov repo kloonis: `git filter-branch --index-filter 'git rm -r --cached --ignore-unmatch docs/skaneeringud CLAUDE.md' --prune-empty -- --all`, seejärel `reflog expire` ja `gc`:

| Kontroll | Tulemus |
|---|---|
| commitid, mis puudutavad neid faile | 0 ✔ |
| repo maht | 59 MB → 354 KB ✔ |
| commiteid | 27 → 25 (kaks commitit sisaldasid ainult neid faile) |

Päris repos tehakse see vahetult enne esimest pushi, autori käsul, varukoopiaga (`git bundle`).

## Leiud

1. **Näidiste nimekiri oli koodis** – etapi 11 mudelid poleks külmutatud `/v1/`-s näha. Nüüd `models/index.json` + `LoadDemoList` (varunimekiri jääb koodi).
2. **Vananenud tekstid**: Transport-vormis oli rida „Diskreetne rada tuleb etapis 7b, mitu kohta kärul etapis 7c“ (ammu tehtud); `EnumLater` ei olnud kasutusel; konnektori vihjetes „etapp 7“. Eemaldatud. Advise: „tuleb versioonis 2.0“.
3. **Avalehe juhendis** oli algul `T` = „raja andmed“; tegelikult valib `T` joonistatava raja. Parandatud.

## Avaldatud (GitHub Pages)

Repo `karelkan/fmss` (avalik), tag `v1.0`, Pages'i allikas GitHub Actions. Esimene töövoo käivitus kukkus avaldamisel (Pages polnud veel sisse lülitatud – kokkupanek õnnestus); pärast sisselülitamist õnnestus.

| Kontroll | Tulemus |
|---|---|
| https://karelkan.github.io/fmss/ | avaleht EGA fondiga, link „Ava FMSS 1.0“ → `v1/` ✔ |
| https://karelkan.github.io/fmss/v1/ | avaekraan → töölaud; File → Load – 3 näidist `index.json`-ist ✔ |
| Näidis-PTS, Simulate → M, F2 | 8:00:00, valmis 84, 10,5 tk/h; kokkuvõte kaasaegses välimuses ✔ |
| Võrk ja konsool | kõik päringud 200 (moodulid, font, `index.json`, mudel), konsoolis vigu pole ✔ |
| Avalik repo | ühtegi faili `docs/skaneeringud/` ega `CLAUDE.md` pole ✔ |

**Mida see EI kontrolli:** Pages'i vahemälu (~10 min) uuendamisel – `/v1/` kood on külmutatud, muutuvad ainult avaleht ja näidismudelid. Ootel tööd etappidest 7b–9 jäävad samaks (PLAAN, VALIDEERIMINE).

# Etapp 11a: kerimine ja suum (versioon 1.1)

Etapi 11 suured mudelid ei mahu EGA ekraanile 48 × 35 ikoonidega. Animaator vähendas ikoone, et kogu mudel mahuks, mistõttu olid suured mudelid EGA-s väga väikeste ikoonidega. Autori mälestuse järgi sai originaali hilisemas versioonis suurt mudelit kerida (väljatrükis seda pole – originaal.md 8.2). Lahendus (DISAIN.md osa 14): EGA kerib terve ikooni kaupa ja ikoon jääb 48 × 35; kaasaegne vähendab kuni 36 pikslini, edasi kerib; lisaks suum (hiire ratas / näpistus, 24 … 144 px) ja lohistamine. Redaktori kaasaegses vaates Ctrl + ratas suumib. Simulaator ei muutunud.

## Testid (`test/anima.test.js`, 5 uut, kokku 188)

| Test | Kontroll |
|---|---|
| ilma kaamerata | View (redaktor) – kogu mudel mahub nagu enne, kerimist pole ✔ |
| EGA väike mudel | 13 × 7: ikoon 48 × 35, keskel, kerimist ega noolt pole; vale `Scroll` → 0 ✔ |
| EGA suur mudel | 26 × 12: nähtav 13 × 7 ikooni, kerimine ümardatakse terveks ikooniks, viiakse piiridesse (0 … 13, 0 … 5); nooled ainult sinna, kus on veel ikoone ✔ |
| kaasaegne automaatne | 72 / 50 / 36 px; 24 × 12 mahub (41,7 px); 41 × 23 → 36 px ja kerimine ✔ |
| kaasaegne suum | piirid 24 … 144 (alla 24, kui muidu ei mahuks); ratta samm sisse × välja = 1; hiire all olev punkt jääb pärast suumi samale ikooni kohale (± 10⁻⁶); suurimast edasi ei suurene; EGA-s suumi pole ✔ |

## Brauseris (no-store server, testmudel 30 × 16 – Näidis-AGV nihutatud suure ruudustiku keskele, `fmss.recent`)

| Kontroll | Tulemus |
|---|---|
| kaasaegne, Simulate | ikoon 36 px, kerimisnooled paremal ja all; nooleklahvid kerivad, nooled ilmuvad ka vasakule ja üles ✔ |
| kaasaegne, ratas | vähendab hiire ümber; suurimal vähendusel mahub kogu mudel, nooled kaovad; suurendab tagasi ✔ |
| kaasaegne, lohistamine ja `0` | lohistamine kerib; `0` – automaatne suurus algusest; simulatsioon jookseb, kärud liiguvad, joonis lõigatakse vaate servas ✔ |
| EGA (F2) | ikoon 48 × 35, kerimine terve ikooni kaupa, nooled servades; olekureal „←→↑↓ Keri“ ✔ |
| redaktor (kaasaegne), Ctrl + ratas | ikoonid väiksemaks, nähtav osa suurem ✔ |
| Näidis-AGV (13 × 8) mõlemas välimuses | nagu enne: mahub, nooli pole, EGA olekurida tavaline ✔ |
| konsool | vigu pole ✔ |
| `tools/site.sh` | paneb kokku, `/v1/` – „versioon 1.1“ ✔ |

## Leiud

1. **F2 järel jäi EGA olekureale kaasaegse välimuse vihje** („Hiire ratas – suum …“), sest hiire all olev ala jäi meelde. Parandatud: EGA-s seda vihjet pole.
2. **Brauseri tööriista lohistamine** ei kerinud esimesel katsel (pärast `0`); JS-iga saadetud pointer-sündmused ja teine lohistamiskatse kerisid. Viga koodis ei leitud – arvatavasti tööriista sündmuste ajastus. Päris hiirega tasub üle vaadata.

**Mida see EI kontrolli:** puuteplaadi näpistust päris seadmel (brauser annab selle `ctrlKey`-ga rattasündmusena – kontrollitud sünteetilise sündmusega). Avaldamine: töövoog võtab koodi tag'ist `v1.1`, mis tuleb teha enne pushi (koos commitiga).

# Etapp 11b: teede ümardusviga (versioon 1.2)

Etapi 11 esimene suur mudel (kinnitustehas: üks suletud konveier, 21 jaama, `Scale` 200, `Speed` 25) katkes kell 4363 s erindiga `Depart`-is: „Cannot read properties of undefined (reading 'Reserved')“.

**Põhjus.** `ShortestPaths` (Dijkstra) liidab sõiduajad ja ümardab summa igal sammul (`RoundPosition`, 0,001). Tee BUF10 → BUF12 samal suletud konveieril:

| Tee | Pikkus (cm) | Aeg (s) |
|---|---|---|
| otse | 7828,319 | 313,13276 → **313,133** |
| BUF1 kaudu | 914,160 + 6914,159 = 7828,319 | 36,5664 → 36,566; + 276,56636 = 313,13236 → **313,132** |

Pikkus on sama, aga ümardamise tõttu oli vahejaama kaudu tee 0,001 s „kiirem“ ja valiti see. Siis oli teel kaks sõitu samal rajal; `PathConnectors` arvab, et sõitude vahel on konnektor – seda polnud. Väikestes mudelites ja testides selliseid arve polnud (kaared π/4, `Scale` 200 ja `Speed` 25 andsid just sellise kombinatsiooni), aga viga võis tekkida igas mudelis.

**Parandus** (`src/fms_sim.js`, DISAIN.md osa 2.3): uus tee on parem ainult siis, kui ta on vähemalt `PATH_TIME_EPSILON` = 0,01 s kiirem või sama kiire vähemate vahejaamadega. Konnektorite kaudu teede valik ei muutu (sealsed ajavahed on sekundites).

| Kontroll | Tulemus |
|---|---|
| test `11b: ShortestPaths – ümardus …` (`test/network.test.js`) – sama arvudega võrk | ilma paranduseta kukub (kaks sõitu), parandusega üks sõit ✔ |
| kõik varasemad testid (sh prototüübiga võrdlus, näidismudelid) | tulemused samad, 189/189 ✔ |
| kinnitustehase mudel (simulaatori koopias) | 3 seemet × 8 h ilma ummikuta ✔ |

# Etapp 11c: näidismudelid – kolm suurt tootmissüsteemi

Kolm uut näidist (`models/kinnitus.fms.json`, `allhange.fms.json`, `reduktor.fms.json`, nimekirjas `models/index.json`), igaühes 12–16 tööpinki. Mudelifailid tehti ajutise generaatoriga (paigutus ASCII-joonisena, marsruudid tabelist); repos on ainult tulemus. Simulaator ja mudelifaili vorming ei muutunud (pärast parandust 11b).

## Allikad ja hinnangud

Ükski allikas ei anna terviklikke tööaegu. Seepärast on enamik arve **hinnatud**: tootjate ja juhtumiuuringute vahemike ning tavaliste lõikeaja normide põhjal. Mudelid on õppenäited, mitte konkreetse tehase koopia.

| Mis | Allikas | Mudelis |
|---|---|---|
| kinnitusdetailide protsessi järjekord (pressimine → keere → karastus → pinnakate → kontroll; mutril keere puuritakse) | [expometals – Fastener manufacturing basics](https://ssr.expometals.net/en/metal-working-basics/fastener-manufacturing-the-basics), [AISC – Whole bolts](https://www.aisc.org/globalassets/modern-steel/archives/2014/10/whole_bolts.pdf), [Hex nut (b2bwiki)](https://b2bwiki.baidu.com/en/encyclopedic/hex-nut-3) | A marsruudid |
| külmpressi kiirus 70–350 tk/min, keermerullimine 50–300 tk/min | [MW Components – Cold-forming](https://www.mwcomponents.com/process/cold-forming-technology), expometals | A: press 60–250, rullimine 90–250 tk/min tüübi järgi (**hinnang** vahemiku sees) |
| mutri keermestaja, optiline sorteerija, lintahi, trummel-tsinkimine | allikas puudub | **hinnang**: keermestaja 80–200 tk/min, sorteerija 200–400 tk/min, ahi 600 kg/h, tsinkimisliin 400 kg/h |
| tükimass | DIN 933 / DIN 934 tabelite suurusjärk | **hinnang**: polt M8 × 40 22 g … M16 160 g, mutter M8 5 g … M16 32 g |
| allhanketehase profiil (4- ja 5-teljelised töötluskeskused, treimine, roostevaba ja alumiinium, elektropoleerimine, meditsiini- ja toiduainetööstus; KMM-mõõtmine) | [HANZA Mechanics Tartu](https://hanza.com/hanza-mechanics-tartu/), [Kolmeks](https://kolmeks.com/en/?p=25354) | B: pinkide liigid ja detailid; mudeli nimi on üldine, tööajad on **hinnatud** (avalikke pole) |
| horisontaalsed töötluskeskused reduktori korpusele: häälestus enne automaatikat kuni 60 min, töötlemine aluse kohta kuni 50 min | [Fastems – Wemco / ABM Greiffenberger](https://www.fastems.com/case/wemco-abm/) | C: korpus 45 min, häälestus HMC-l 5 min (alustega süsteem) |
| reduktori tootmise taust (alustega süsteem, hammasrataste lihvimine kui kitsaskoht) | [Liebherr – Kordel](https://www.liebherr.com/en-de/gear-technology-and-automation-systems/information-service/customer-magazine/customer-magazine-2020/kordel-phs-1500/pallet-handling-at-kordel-3819346), [Gear Solutions (KAPP NILES)](https://gearsolutions.com/?p=47066) | C marsruudid (**hinnatud** ajad) |
| CNC-pinkide MTBF 3442 min ja MTTR 78 min (enne ennetavat hooldust) | [lõputöö, DPU](https://libdoc.dpu.ac.th/thesis/Kittipich.Mon.pdf) | C: `CrashMean` 206 520 s, `RepairMean` 4680 ± 1800 s (kõrvalekalle **hinnang**). Allikas on MTBF kalendriaeg, mudelis töötlemisaeg – rikkeid on veidi vähem kui päris tehases |
| ahju rike | allikas puudub | A: ahjudel rike keskmiselt 4 h töötlemise kohta, remont 45 ± 15 min (**hinnang**; vale karastus → kast on praak) |

## Mudelid

**A. Kinnitustehas (poldid ja mutrid)** – 16 pinki, 8 tüüpi, ruudustik 22 × 8, üks suletud konveier (14 alust, 25 cm/s, ikoon 2 m). **Detail = kast**: poldid 100 kg, mutrid 25 kg (`Batch` näitab tükke kastis, nt polt M8 4545 tk). Kõik pingid on ühe operatsiooniga, häälestust pole (iga pink teeb kõiki suurusi – lihtsustus). Ühiste etappide (ahi, tsinkimine, sorteerimine) puhvrid 4 kohta, teised 2.

| Tüüp | Marsruut: operatsioon keskmine ± kõrvalekalle (s) |
|---|---|
| Polt M8 | külmpressimine 1360 ± 70 → keermerullimine 1090 ± 50 → karastamine 600 ± 30 → tsinkimine 900 ± 50 → sorteerimine 910 ± 50 |
| Polt M10 | külmpressimine 950 ± 50 → keermerullimine 710 ± 40 → karastamine 600 ± 30 → tsinkimine 900 ± 50 → sorteerimine 480 ± 20 |
| Polt M12 | külmpressimine 790 ± 40 → keermerullimine 580 ± 30 → karastamine 600 ± 30 → tsinkimine 900 ± 50 → sorteerimine 350 ± 20 |
| Polt M16 | külmpressimine 630 ± 30 → keermerullimine 420 ± 20 → karastamine 600 ± 30 → tsinkimine 900 ± 50 → sorteerimine 190 ± 10 |
| Mutter M8 | mutripressimine 1200 ± 60 → keermepuurimine 1500 ± 80 → karastamine 150 ± 10 → tsinkimine 230 ± 10 → sorteerimine 750 ± 40 |
| Mutter M10 | mutripressimine 620 ± 30 → keermepuurimine 910 ± 50 → karastamine 150 ± 10 → tsinkimine 230 ± 10 → sorteerimine 340 ± 20 |
| Mutter M12 | mutripressimine 490 ± 20 → keermepuurimine 740 ± 40 → karastamine 150 ± 10 → tsinkimine 230 ± 10 → sorteerimine 250 ± 10 |
| Mutter M16 | mutripressimine 330 ± 20 → keermepuurimine 590 ± 30 → karastamine 150 ± 10 → tsinkimine 230 ± 10 → sorteerimine 160 ± 10 |

Pingid: KP1–KP3 külmpress, MP1–MP2 mutripress, KR1–KR2 keermerullija, KT1–KT2 mutrikeermestaja, AH1–AH2 lintahi (rikked), TS1–TS3 tsinkimisliin, OS1–OS2 optiline sorteerija. Ajad: tükke kastis / kiirus (ahi ja tsinkimine: mass / kg/h).

**B. Allhanketehas (CNC-töötlus)** – 15 pinki, 12 tüüpi, ruudustik 33 × 8, kolm osakonda (treimine, freesimine, viimistlus) – kolm suletud konveierit, vahel konnektorid CON1, CON2. Treipinkidel kaks operatsioonide perekonda (`treimine (võll)` ja `treimine (äärik)`) ja 5-teljelistel kaks (`korpus`, `tiivik`) – perekonna vahetus annab häälestuse (treipink 10 min, 5-teljeline 15 min). Liitmikul on alternatiivne marsruut. Viimistluse ühiste pinkide puhvrid 5 kohta, teised 2.

| Tüüp | Marsruut: operatsioon keskmine ± kõrvalekalle (s) |
|---|---|
| Võll Ø20 | treimine (võll) 420 ± 40 → freesimine 240 ± 20 → lihvimine 300 ± 30 → pesemine 90 ± 10 |
| Võll Ø40 | treimine (võll) 720 ± 70 → freesimine 300 ± 30 → lihvimine 480 ± 50 → pesemine 150 ± 20 → mõõtmine 240 ± 20 |
| Puks | treimine (äärik) 300 ± 30 → pesemine 90 ± 10 |
| Äärik DN50 | treimine (äärik) 540 ± 50 → freesimine 360 ± 40 → silumine 240 ± 20 → pesemine 90 ± 10 |
| Äärik DN80 | treimine (äärik) 780 ± 80 → freesimine 480 ± 50 → silumine 300 ± 30 → pesemine 150 ± 20 → mõõtmine 240 ± 20 |
| Kronstein Al | freesimine 600 ± 60 → silumine 180 ± 20 → pesemine 90 ± 10 |
| Kronstein RV | freesimine 900 ± 90 → silumine 240 ± 20 → elektropoleerimine 420 ± 40 → pesemine 90 ± 10 |
| Korpus Al | 5-teljeline (korpus) 1500 ± 150 → silumine 300 ± 30 → pesemine 150 ± 20 → mõõtmine 360 ± 40 |
| Kaas Al | freesimine 720 ± 70 → silumine 180 ± 20 → pesemine 90 ± 10 |
| Tiivik | treimine (äärik) 480 ± 50 → 5-teljeline (tiivik) 1800 ± 180 → elektropoleerimine 420 ± 40 → pesemine 150 ± 20 → mõõtmine 360 ± 40 |
| Liitmik | 1) treifreesimine 600 ± 60 → elektropoleerimine 300 ± 30 → pesemine 90 ± 10<br>2) treimine (äärik) 540 ± 50 → freesimine 360 ± 40 → elektropoleerimine 300 ± 30 → pesemine 90 ± 10 |
| Ventiilikorpus | treifreesimine 900 ± 90 → 5-teljeline (korpus) 1200 ± 120 → elektropoleerimine 420 ± 40 → pesemine 150 ± 20 → mõõtmine 360 ± 40 |

Pingid: TR1–TR3 CNC treipink, TK1 treitöötluskeskus, VT1–VT3 vertikaalne töötluskeskus, 5X1–5X3 5-teljeline töötluskeskus, LI1 ümarlihvpink, SI1 silumine, PE1 pesumasin, EP1 elektropoleerimisliin, KMM1 koordinaatmõõtemasin.

**C. Reduktori FMS (AGV-d ja rikked)** – 12 pinki, 7 tüüpi, ruudustik 19 × 9, diskreetne rada: **ühesuunaline ring** (iga lõik noolega – kahesuunalisel ringil 3+ käruga oleks 7b leid 6), 4 AGV-d, 80 cm/s, laadimine 30 s, ikoon 3 m. Detail = detail kinnitusrakisega alusel; karastus on väljaspool süsteemi (allhange). Rikked kõigil töötlemispinkidel (mitte pesumasinal ega KMM-il). Puhvrid 3, ühistel pinkidel (LS1, HL1, PE1, KMM1) 5.

| Tüüp | Marsruut: operatsioon keskmine ± kõrvalekalle (s) |
|---|---|
| Sisendvõll | treimine 600 ± 60 → hambafreesimine 900 ± 90 → välislihvimine 600 ± 60 → hammaste lihvimine 600 ± 60 → pesemine 120 ± 10 → mõõtmine 240 ± 20 |
| Väljundvõll | treimine 900 ± 90 → välislihvimine 720 ± 70 → pesemine 120 ± 10 → mõõtmine 240 ± 20 |
| Hammasratas z23 | treimine 480 ± 50 → hambafreesimine 720 ± 70 → sisselihvimine 420 ± 40 → hammaste lihvimine 480 ± 50 → pesemine 120 ± 10 |
| Hammasratas z61 | treimine 720 ± 70 → hambafreesimine 1500 ± 150 → sisselihvimine 480 ± 50 → hammaste lihvimine 900 ± 90 → pesemine 120 ± 10 → mõõtmine 240 ± 20 |
| Vaheratas | treimine 540 ± 50 → hammaste pistmine 1200 ± 120 → sisselihvimine 420 ± 40 → pesemine 120 ± 10 |
| Korpus | freesimine (korpus) 2700 ± 270 → pesemine 180 ± 20 → mõõtmine 600 ± 60 |
| Kaas | freesimine (kaas) 1200 ± 120 → pesemine 120 ± 10 → mõõtmine 240 ± 20 |

Pingid: TR1–TR2 CNC treipink, HF1–HF2 hambafreespink, HP1 hammaste pistmispink, LV1 välislihvpink, HMC1–HMC2 horisontaalne töötluskeskus, LS1 sisselihvpink, HL1 hammaste lihvpink, PE1 pesumasin, KMM1 koordinaatmõõtemasin. Kõigis mudelites on jaotus kolmnurkne, kõrvalekalle 5–10 %.

## Tulemused (8 h, seemned 1–5, invariandid igal sekundil – ummikuid ja parkimisi 0)

| | A. Kinnitustehas | B. Allhanketehas | C. Reduktori FMS |
|---|---|---|---|
| valmis | 58–67 kasti | 103–109 detaili | 63–68 detaili |
| läbilaskevõime kokku / 4–8 h | 7,3–8,4 / 8,8–10,8 tk/h | 12,9–13,6 / 15,0–16,0 tk/h | 7,9–8,5 / 8,5–10,0 tk/h |
| tsükliaeg | 175–195 min | 92–96 min | 139–147 min |
| detaile süsteemis (`Kl`) | 31 (0,4) | 23 (0,3) | 24 (0,4) |
| rakendatus (seeme 1) | 44–78 %, suurim KT1 | 36–82 %, suurim 5X3 (treipingid 70–80 %, sh häälestus 21–27 %) | 44–94 %, suurim HMC1 |
| tsükliaja osad (seeme 1) | töötlemine 29, laadimine 7, transport 19, ootamine 45 % | töötlemine 28, häälestus 5, laadimine 10, transport 12, ootamine 44 % | töötlemine 30, laadimine 10, transport 6, ootamine 54 % |
| rikked / praak | 1–4 / 1–4 (ahi) | – | 0–2 / 0–1 |
| transport | konveier liigub 61 % (seisab laadimiste ajal) | konveierid liiguvad 73–85 %; CON1 121, CON2 112 ülekannet | AGV: kokkupõrkeid 0, kõrvalepõikeid 254, käru koormaga 27 % ajast |

**Käsitsi arvutatud ülempiir.** Ühe tsükli (iga tüüp üks detail, esimene marsruut) töö pingi kohta: operatsioon + 2 × pingi laadimine, jagatud sama operatsiooniga pinkidele.

| Mudel | Suurim töö tsüklis | Ülempiir | Simulatsioon 4–8 h | Selgitus |
|---|---|---|---|---|
| A | OS1–OS2 36,6 min / 8 kasti | 13,1 tk/h | 8,8–10,8 | konveier seisab ~40 % ajast – iga laadimine (rada ↔ jaam 10 s, ladu 20 s) peatab kogu ringi; ~180 s seisakut kasti kohta |
| B | KMM1 36,0 min / 12 detaili | 20,0 tk/h | 15,0–16,0 | treipingid: 22 min tööd tsüklis + perekonna vahetused (~2 × 10 min) ≈ 42 min → **~17 tk/h** – häälestus on kitsaskoht |
| C | HL1 39,0 min / 7 detaili | 10,8 tk/h | 8,5–10,0 | HMC: (2700 + 1200 + 4 × 120) / 2 = 36,5 min + vaheldumise häälestus 5 min ≈ 41,5 min → **10,1 tk/h**; HMC1 rakendatus 94 % |

Simulatsioon jääb kõigil ülempiiri alla ja vahe on seletatav. Kitsaskohad on usutavad: kinnitustehases transport, allhankes väikeste partiide häälestus, reduktoritootmises korpuse töötlus.

## Leiud

1. **Simulaatori viga** (`ShortestPaths` ümardus) – leitud mudeliga A, parandatud versioonis 1.2 (etapp 11b).
2. **Partii (`Batch`) ja prioriteet ei mõjuta sissetoomist**: `AdmitWorkpieces` võtab alati kõige vähem alustatud tüübi – kõiki tüüpe tuleb võrdselt (1 : 1 : …) ja järjest vaheldumisi. Partii väli on vormis ja aruandes, aga simulatsioonis ei kasutata. Mudelites valiti tüübid, mille võrdne kogus on mõistlik. Tagajärg B-s: treipink vahetab perekonda peaaegu iga detaili järel (häälestus 21–27 % ajast) – päris tehases tehtaks partiid. Idee 2.0-le: sissetoomine partiide kaupa (originaali „partiid“ valikuna, DISAIN.md 5.2).
3. **Häälestus tuleb ainult operatsiooni nime vahetusel** (`LastOp`) – tüübi vahetus ise häälestust ei anna. Seepärast on B-s ja C-s operatsioonide nimedes perekond (nt `treimine (võll)`).
4. **Ühiste pinkide väikesed puhvrid piiravad voogu.** Ummiku vältimise reegel (pink alustab alles siis, kui järgmise pingi koht on broneeritud, DISAIN.md 3.3) hoiab broneeringuid kaua – 2-kohalised puhvrid olid broneeringuid täis, kuigi füüsiliselt tühjad, ja eelmised pingid seisid. C-s seisid mõlemad treipingid, sest Vaheratas ootas nende puhvris sisselihvpingi broneeringut. Suuremad puhvrid ühistel pinkidel: B +35 % (püsiseisus 11,5 → 16 tk/h), C +20 % (7,8 → 9,5 tk/h). A-s mõju väike (seal piirab konveier). Ummikuid ei tekkinud – reegel töötab, aga nõuab puhvrimahtu. See on disaini teadlik hind, mitte viga.
5. **Pidev konveier seisab iga laadimise ajal** (DISAIN.md 3.1) – suures süsteemis on see kitsaskoht (A: ~40 % seisakut). Päris tehases oleks jaamades eraldi ülekandekohad või kahveltõstukid.
6. **EGA kokkuvõtte aknas jäävad nupud ekraani alla**, kui pinke on palju (kokkuvõte näitab kuni 6 pinki ja 6 puhvrit + ülejäänud read – kõrgus ületab 350 pikslit). Kaasaegses välimuses mahub. Klaviatuur (Enter / nooled) töötab, aga nuppe pole näha. **Parandatud versioonis 1.3**: `SimSummaryLines` (nüüd `fms_rep.js`-is) näitab nii palju pinke ja puhvreid, kui dialoogi mahub (`MessageBoxMaxLines`, EGA-s 19 rida); väikestes mudelites ei muutu midagi. Test `1.3: kokkuvõte …` (`test/report.test.js`): kolmes suures mudelis ≤ 19 rida, vähemalt üks pink ja „… ja veel“; Näidis-PTS ja Näidis-AGV samad mis ilma piirita.
7. **EGA Load-aknas lõigati pikk nimi** („Allhanketehas (mehaaniline töötlus)“) – nimi lühendati: „Allhanketehas (CNC-töötlus)“.

## Brauseris (no-store server)

| Kontroll | Tulemus |
|---|---|
| File → Load | 6 näidist nimekirjast ✔ |
| Kinnitustehas, EGA, Simulate | ikoon 48 × 35, kerimine paremale, olekurida „←→↑↓ Keri“; M → 8:00:00, valmis 67, 8,4 tk/h, rikkeid 1 – sama mis Node'is ✔ |
| Kinnitustehas, kaasaegne | kokkuvõte koos nuppudega; „Aruanne“ – 369 rida (Static, Dynamic, aegrida, sündmused: Crash 1, Repair 1) ✔ |
| Kinnitustehas, EGA kokkuvõte (1.2) | nupud ekraani all (leid 6) ✗ |
| Allhanketehas, EGA, M → kokkuvõte (1.3) | 2 pinki, 2 puhvrit, „… ja veel 13“, 3 rada, 2 konnektorit; nupud OK ja Aruanne nähtaval; Aruanne → 370 rida EGA aknas ✔ |
| Reduktori FMS, kaasaegne | 4 AGV-d ühesuunalisel ringil, Event Listis `Crash` ✔ |
| Allhanketehas, kaasaegne | kolm konveierit ja konnektorid; suum vähendab nii, et kogu mudel on näha ✔ |
| konsool | vigu pole ✔ |

**Mida see EI kontrolli:** tööaegade vastavust konkreetsele tehasele (hinnangud); C aruannet EGA-s (sama kood); max-režiimi kiirust nähtava paaniga (peidetud paanis aeglustub `requestAnimationFrame`, Node'is jookseb 8 h ~0,3 s).

# Etapp 11d: simulatsiooni lõpurežiim (versioon 1.4)

Uued väljad `Sim.EndMode` (Kellani / Kellani ja pink tühi / Kellani ja liin tühi / Tehas tühjaks / Partiid lõpuni) ja `Sim.OrderSequence` (Segamini / Partii järjest) – [DISAIN.md](DISAIN.md) osa 20, otsus [PLAAN.md](PLAAN.md) 11d. Testid `test/end.test.js` (L0–L13, 22 testi), kokku `npm test` 215/215. Invariandid igal sekundil kõigis simulatsioonides.

## Ühilduvus

- Vaikimisi (`Time`, `Mixed`) on aruanne bitt-täpselt sama mis ilma väljadeta (L0: Näidis-PTS, Näidis-AGV, riketega) ja kõik 193 vana testi on rohelised.
- Allhanketehas on 1.4-s tellimus (`Order`, Partii järjest, 4 tk tüübist = 48 detaili). **11c tulemused kehtivad Kellani + Segamini režiimis** (partii ei mõjuta Segamini järjekorda): seeme 1 – 108 detaili, 13,5 tk/h (L13).

## Käsitsi arvutatud

| Test | Mudel | Ootus | Tulemus |
|---|---|---|---|
| L1 B, C | H (avatud konveier, MT1 300 s, MT2 200 s), T = 200 | WP0 töötlemine MT1-s t=48…348, puhvrisse t=358 → lõpp **358**, detail BUF1-s (MT2 operatsioon tegemata), lõpetamine 158 s | ✔ (olek `WAIT_PICKUP` – BUF2 koht broneeriti enne töötlemist, aga sõitu ei tule) |
| L1 D | H, T = 400 | detail tehakse lõpuni – lõpp tema lahkumisel, sama aeg mis Kellani-režiimis pika kestusega (683); perioodi 0…T näitajad = Kellani T = 400 | ✔ |
| L2 E | H, partii 1, MT1 rike pärast 100 s töötlemist, remont 120 s | crash.test.js R1/R2: praak lahkub t=348, **asendus** WP1 tuleb t=348 ja lahkub t=1038 → makespan **1038**, sisse 2, valmis 1, praak 1 | ✔ |

## Lõpuseis vastab tabelile (L4, kõik 6 näidist, seeme 1)

B: ükski detail pole pingis. C: lisaks alused, kärud (ka broneeringud) ja konnektorid on tühjad ja ükski valmis detail ega praak pole süsteemis. D: süsteem on tühi, valmis + praak = sisse. Kõigis: pärast T uusi ei tooda (sisse = Kellani-režiimi oma); läbilaskevõime, detailide keskmine arv, pinkide, puhvrite ja radade näitajad = Kellani-režiimi omad (periood 0…T); ummikuid ega ülempiiri pole; lõpetamise aeg B ≤ C ≤ D.

| Mudel (T = 8 h) | A: valmis, sees | B: kestis / lisaks / jäi | C: kestis / lisaks / jäi | D: kestis / lisaks / jäi | E (3 tk tüübist): kokku, makespan Segamini / Partii järjest |
|---|---|---|---|---|---|
| Näidis-PTS | 84, 12 | 0:03:25 / +0 / 12 | 0:05:21 / +2 / 10 | 1:27:47 / +12 / 0 | 6: 0:45:43 / 0:47:12 |
| Näidis-PTS riketega | 76, 12 | 0:04:16 / +0 / 12 | 0:04:16 / +1 / 11 | 1:31:11 / +11, praak 1 / 0 | 6: 0:51:49 / 0:53:18 |
| Näidis-AGV | 138, 13 | 0:02:19 / +0 / 13 | 0:02:19 / +1 / 12 | 1:07:50 / +13 / 0 | 6: 0:31:29 / 0:31:12 |
| Kinnitustehas | 67, 31 | 0:26:00 / +0 / 31 | 0:26:00 / +5 / 26 | 2:38:28 / +30, praak 1 / 0 | 24: 3:38:16 / 3:48:40 |
| Allhanketehas (partii 10, Segamini) | 108, 23 | 0:17:30 / +0 / 23 | 0:17:30 / +1 / 22 | 1:56:20 / +23 / 0 | 36: 3:45:57 / 4:26:42 |
| Reduktori FMS | 65, 24 | 0:09:58 / +0 / 24 | 0:09:58 / +3 / 21 | 2:46:54 / +24 / 0 | 21: 4:04:34 / 3:41:29 |

B ja C kestavad sama kaua, kui viimane lõpetav pink on ka viimane tegevus (pärast teda pole valmis detaili sõitu, mis kestaks kauem). Tsükliaeg kasvab D-s veidi (Näidis-PTS 3663 → 3907 s): Kellani-režiimis jäid pikalt oodanud detailid arvestusest välja.

## Muud testid

- **L3**: tellimus 1000 tk tüübist, T = 1 h – tulemus sama mis Kellani (valmis, sisse, rakendatus, tüübid), „tellimus jäi pooleli: n / 2000“.
- **L5**: tellimus (3 tk tüübist) Segamini ja Partii järjest – igast tüübist täpselt 3 valmis, süsteem tühi, makespan < T (Näidis-PTS, riketega, AGV, Reduktor).
- **L6**: järjekord – Partii järjest Kellani-režiimis ringiratast `Priority` järgi (Äärik 2, Võll 3, Äärik 2, …), tellimuses üks kord; Segamini vaheldumisi nagu varem.
- **L7**: partii 0 – tüüpi ei tooda üheski režiimis; `CheckModel` lubab 0, keelab −1 ja tundmatu `EndMode` / `OrderSequence`.
- **L8**: Tehas tühjaks, T = 10 min – ülempiir 2T = 20 min, „katkes“, süsteemi jääb detaile.
- **L10**: lõpetamine samm-sammult (animaator) = `SimRun`; `ENDING` ainult pärast T.
- **L11, L12**: vorm → mudel (`SubmitModelForm`, `CheckModel`); nimed ≤ 20 märki, vihjed ≤ 74; kokkuvõttes lõpetamise ja tellimuse read, suures mudelis ≤ 19 rida (EGA), uued read ≤ 70 märki ka äärmuslike arvudega; Static ja Dynamic read ≤ `REPORT_WIDTH` kõigis režiimides.

## Partii järjest ja häälestus (L9, Allhanketehas, seemned 1–5)

Treipingid TR1–TR3 vahetavad operatsioonide perekonda (häälestus 10 min). Häälestuse osakaal ja makespan / läbilaskevõime:

| Tellimus tüübist | Segamini: häälestus, makespan | Partii järjest: häälestus, makespan |
|---|---|---|
| 2 tk (24) | 16–17 %, 2,9–3,2 h | 14 %, 3,2 h |
| 4 tk (48, näidis) | 16–20 %, 4,5–5,1 h | 6–9 %, 5,1–5,4 h |
| 8 tk (96) | 19–22 %, 7,7–8,0 h | 4 %, 11,3–12,1 h |
| Kellani 8 h, partii 4 / 8 ringiratast | 23–26 %, 12,9–13,6 tk/h | 13–14 % / 6–8 %, 11,9–12,3 / 9,4–10,0 tk/h |

L9: Partii järjest annab treipinkidele alla 60 % Segamini häälestusajast (kõik 5 seemet).

## Leiud

1. **Partii järjest vähendab häälestust, aga makespan kasvab.** Üks tüüp korraga koormab ainult oma marsruudi pinke (nt 4 Korpust → 5-teljelised, teised ootavad). Allhanketehases on häälestus 10–15 min, aga tüüpide marsruudid on erinevad – tasakaalu kadu on suurem kui häälestuse võit. 11c leid 2 ootus („päris tehases tehtaks partiid“) kehtib siis, kui häälestus on pikk või marsruudid sarnased. Hea küsimus 2.0 nõustajale: partii suurus ja järjekord (nt kaks tüüpi korraga, erinevate pinkidega).
2. **`Batch` tähendab Kinnitustehases tükke kastis** (4545) – Partii järjest või Partiid lõpuni sellega pole mõistlik (Kellani + Partii järjest: ainult Polt M8, 30 kasti). Mudelit ei muudetud; Workpiece data vihje selgitab välja tähendust.
3. **Ülempiir 2T on lühikese kestusega tihe**: Näidis-PTS, T = 30 min – Tehas tühjaks katkes 1:00:00, süsteemi jäi 6 (tühjenemine võtab ~1,5 h). 8 h juures varu suur (pikim D 2,8 h).
4. **Lõpetamise ajal on ummiku tuvastus B-s ja C-s välja lülitatud** – muidu peaks täis puhvri sissetulev detail, mida pink ei võta, „ummikuks“ ja pargitaks.
5. **Brauseris leitud ja parandatud**: Model data vihje rida oli EGA-s liiga pikk (lõigati); Static „Lõpp“ rida ja Dynamic läbilaskevõime rida olid üle 74 märgi (murtud kaheks); EGA olekurida hüppas T-l ühelt realt kahele (`GeneralWorst`); pausi ajal kadus „lõpetab“ („lõpetab, paus“). Testid lisatud (L11, L12).

## Brauseris (no-store server, testmudelid `fmss.recent`-is)

| Kontroll | Tulemus |
|---|---|
| EGA, Model data | read „Lõpp“ (Tehas tühjaks ▸) ja „Tüüpide järjekord“ (Segamini ▸), vihje 5 rida mahub ✔ |
| EGA, Tehas tühjaks T = 30 min, M | kokkuvõte: „Lõpp „Tehas tühjaks“: lõpetamine katkes kell 1:00:00, süsteemi jäi 6“ (enne lühendamist), läbilaskevõime „0…0:30:00“ ✔ |
| EGA, Tehas tühjaks T = 5 min, N | olekurida „0:05:31/0:05:00 ×10 lõpetab, paus …“ ✔ |
| kaasaegne, Tehas tühjaks | kokkuvõte lõpetamise reaga ✔ |
| kaasaegne, Partiid lõpuni (3 tk, Partii järjest) | olekurida „valmis 0/6“ … „6/6“; kokkuvõte „Tellimus (Partii järjest) täidetud: 6 / 6, aeg 0:47:12“; aruanne – olek „tellimus täidetud“, Static Lõpp ja tellimuse read ✔ (enne murdmist üks rida liiga pikk) |
| EGA, File → Load → Allhanketehas, M | „Tellimus (Partii järjest) täidetud: 48 / 48, aeg 5:20:58“ (sama mis Node'is), kokkuvõte koos nuppudega mahub; aruanne EGA aknas, read mahuvad ✔ |
| avaekraan | „versioon 1.4“ ✔ |
| `site/index.html` | osa „Kuidas simulatsioon lõpeb“ tabeliga, nupp „Ava FMSS 1.4“ ✔ |
| konsool | vigu pole ✔ |

**Mida see EI kontrolli:** animatsiooni nähtava paaniga (peidetud paanis on `requestAnimationFrame` aeglane – kasutati sammu `N`); C ja B kokkuvõtet EGA-s brauseris (sama kood, test L12); 1.4 saiti GitHub Pages'is (push ja tag v1.4 alles tulevad).

---

# Etapp 12: dokumentatsioon

Dokument `site/doc/index.html` (saidil `/doc/`), [DISAIN.md](DISAIN.md) osa 21. Simulaator ei muutunud. Testid `test/doc.test.js` (D1–D6), kokku `npm test` 221/221.

## Testid

| Test | Tulemus |
|---|---|
| **D1** sõnastik | kõik 189 DISAIN.md osa 12.2 rida on dokumendi tabelites 7.3 samade nimede ja tunnusega; dokumendis pole lisaridu ✔ |
| **D2** EventHandlerid | kõik 11 `EventHandlers` käsitlejat on tabelis 7.2 õige sündmuse ja koodi päisekommentaari tunnusega ✔ |
| **D3** joonised mudelitest | joonised 3.3 (Näidis-AGV), 4.1 (Näidis-PTS) ja 9.1 (Reduktori FMS) on täpselt `LayoutSvg` väljund mudelifailist ✔ |
| **D4** viited | sisukorra lingid, tekstis viidatud joonised ja tabelid (v.a „diplomitöö tabelist …“) ja pildid on olemas; joonise numbrid ei kordu ✔ |
| **D5** versioon | tiitellehel ja jaluses on `package.json` versioon (1.4); tabeli 8.2 testide arvud annavad kokku tekstis oleva arvu ✔ |
| **D6** sait | `tools/site.sh` paneb `doc/index.html` ja pildid saidile, EGA font on `../v1/fonts/`; avaleht viitab `doc/`-le ✔ |
| **Testi kontroll** – meelega vead: sõnastiku tunnus muudetud ja uus nimi lisatud, joonise 4.1 koordinaat muudetud, joonise number korduv | D1, D3 ja D4 kukkusid kohe; pärast taastamist rohelised ✔ |

## Sisu kontroll

| Kontroll | Tulemus |
|---|---|
| **Arvud tekstis** | näidismudelite tulemused (tabel 9.1) jooksutati uuesti (`SimRun`, 8 h, seeme 1) – samad mis VALIDEERIMINE.md etappides 4–11d; testide arvud failide kaupa `node --test` väljundist |
| **Little'i seadus** (peatükk 2.3) | Näidis-PTS: λW = 10,5 / 3600 × 3663 ≈ 10,7, WIP 12; Näidis-AGV 12,1 vs 13; Kinnitustehas 24,4 vs 31 (pikk algus tühjast süsteemist). Vahe seletatud dokumendis |
| **Kirjandus** | viited [2]–[8] kontrolliti veebist (köide, number, leheküljed); Browne jt 1984 artikli numbrit ei leitud – jäeti välja |
| **Brauseris** (no-store server) | hele ja tume teema, telefoni laius (375 px) ilma horisontaalse kerimiseta; joonised mõlemas teemas loetavad |
| **Prinditult** (Chrome, A4) | tiitelleht eraldi lehel, peatükk uuelt lehelt, lehekülje number all; joonised ei murdu, pikad tabelid jätkuvad järgmisel lehel; koodiplokid murduvad reale |

## Leiud

1. **Mudelijoonised käsitsi oleksid vananenud.** Seepärast teeb paigutuse joonised `tools/layout_svg.js` mudelifailist ja test D3 võrdleb – kui näidis muutub, tuleb joonis uuesti genereerida.
2. **Sõnastiku kahekordne pidamine** (DISAIN.md ja dokument) on teadlik valik (kasutaja otsus: käsitsi ja testiga); D1 hoiab need kooskõlas. Rollide sõnastus on sama, eemaldatud on ainult viited „(osa N)“.
3. **Ekraanipildid** tehti lõuendist (`toBlob`) – EGA 960 × 720 (4 : 3), kaasaegne 1280 × 720. Peidetud paanis on `requestAnimationFrame` aeglane, seepärast juhiti animaatorit klahvisündmustega.

**Mida see EI kontrolli:** teksti sisulist õigsust automaatselt – selle peab autor üle lugema; pilte (need võivad vananeda, kui liides muutub – test kontrollib ainult, et failid on olemas); saiti GitHub Pages'is (push alles tuleb).

---

# Etapp 12b: Mootoriosade tehas (versioon 1.5)

Seitsmes näidis `models/mootor.fms.json` – suurim mudel ja koormustest. Mudelifail tehti ajutise generaatoriga (osakonnad ringidena, pingid ja konnektorid jaamadena); repos on ainult tulemus. Simulaator ei muutunud; muutus Simulate kokkuvõte (`SimSummaryLines`, DISAIN.md osa 18). Testid: `test/publish.test.js` L1, L4 (8 h, invariandid), `test/end.test.js` L4, L5, `test/report.test.js` 1.3/1.5; kokku `npm test` 224/224.

## Mudel

Neli osakonda, ruudustik 39 × 20 (mahub redaktorisse), `Scale` 250, jaotus kolmnurkne, kõrvalekalle 8 %. Tööajad on **hinnatud** (mootoriosade mehaanilise töötluse tavalised suurusjärgud, 11c allikate vaimus), mudel on õppenäide.

| Osakond | Rada | Pingid |
|---|---|---|
| A võllid | konveier, 8 alust, 30 cm/s | TR1–TR4 treipink (rikked), FR1 kiilsoonte frees, PU1 sügavpuurimine, LV1–LV2 välislihvpink, NL1 nukkvõlli lihvpink |
| B hammasrattad ja väikedetailid | konveier, 8 alust, 30 cm/s | TR5–TR6 treipink (rikked), HF1–HF2 hambafrees, HL1 hammaste lihvpink, VT1–VT2 vertikaalne töötluskeskus, SL1 sisselihvpink |
| C korpused ja transport | AGV, ühesuunaline ring, 6 käru, 80 cm/s; FromCS | HMC1–HMC4 (plokk / pea, häälestus 15 min), HMC5–HMC6 (Al korpused), HN1 hoonimine, 5X1 klapipesad (rikked) |
| D viimistlus ja kontroll | konveier, 14 alust, 40 cm/s; ToCS, SysOut | SI1 silumine, PE1–PE2 pesumasin, LT1 lekketest, TB1 tasakaalustus, KMM1–KMM2 mõõtmine |

Konnektorid: A ↔ C 3, B ↔ C 3, C ↔ D 5 (paralleelsed). 16 tüüpi: silindriplokk, plokikaas, väntvõll, nukkvõll, tasakaaluvõll, ajamivõll, keps, hooratas, kolm hammasratast, õlivann, ajamikaas, õlipumba ja veepumba korpus (alternatiivne marsruut), väljalaskekollektor. `Kl` 0,2.

## Kitsaskohtade otsimine (seeme 1, 24 h)

| Samm | Läbilaskevõime | Mõõtmine |
|---|---|---|
| üks konnektor osakonna kohta, konveierid 5–6 alust 20 cm/s | 4,0 tk/h | pingid 80–95 % jõude, sissetulevates puhvrites keskmiselt 17 detaili; viimistluse puhvrid broneeringuid täis (3,3 / 4), kuigi füüsiliselt tühjad |
| viimistluse puhvrid 4 → 12 | 9,3–9,5 | ei aidanud – ainult detaile süsteemis rohkem |
| `Kl` 0,3 → 0,6 | 9,2–9,5 | ei aidanud |
| 3 paralleelset konnektorit osakonna kohta | 8,1 (8 h) | C ↔ D konnektorid 100 % hõivatud – broneering kogu tee ajaks (DISAIN.md 2.3) |
| C ↔ D 5 konnektorit | 9,9 | konnektoris seisab detail 55–86 % ajast – ootab viimistluse konveierit (105 m ring, 20 cm/s ≈ 9 min ring, iga detail 4–6 sõitu) |
| A/B 8 alust 30 cm/s, D 14 alust 40 cm/s | 19,8 | viimistluse konveier seisab 37 % (iga laadimine peatab ringi); pingid 13–71 % |
| `Kl` 0,3 → 0,2 | 19,7 | tsükliaeg 126 → 94 min (Little'i seadus) |

## Tulemused

| Kontroll | Tulemus |
|---|---|
| 8 h, seemned 1–5, invariandid igal sekundil | ilma ummikuta ja parkimisteta, 16,9–18,1 tk/h, tsükliaeg 93–95 min ✔ |
| 24 h, seemned 1–5 | 19,7–19,9 tk/h, tsükliaeg 92–95 min, rikkeid 7–16 ✔ |
| tellimus 4 tk tüübist (64), invariandid | Segamini 4:53, Partii järjest 6:07 (sama muster mis 11d leid 1) ✔ |
| Tehas tühjaks (D) | lõpetamine 2:57, süsteem tühi ✔ |
| L4 (B, C, D lõpuseis tabeli järgi), L5 (tellimus 3 tk) | ✔ |
| arvutusaeg | 8 h ~0,9 s, 24 h ~1,5 s (koos invariantidega 8 h ~0,9 s) |
| redaktor (brauser, kaasaegne) | „kontroll korras“ |

## Leiud

1. **Konnektori broneering kogu tee ajaks on suures mudelis peamine kitsaskoht** (teadaolev piirang 3, DISAIN.md 2.3, 7a leid 2). Kui kõik detailid lähevad läbi samade konnektorite (siin viimistlusse), on need kogu aeg kinni. Mudelis aitavad paralleelsed konnektorid; simulaatoris oleks lahendus konnektori mahutavus > 1 või broneering alles lähenedes – idee 2.0-le.
2. **Pikk pidev konveier on transpordi kitsaskoht**, sest iga laadimine peatab kogu ringi (11c leid 5). Kiirus ja aluste arv mõjuvad rohkem kui puhvrid.
3. **Puhvrite suurendamine ei aita, kui piirab transport** – see tõstab ainult detailide arvu süsteemis (`Kl` loeb kohti).
4. **EGA kokkuvõte ei mahtunud ekraanile** (29 rida, lubatud 19): pinkide ja puhvrite lühendamine (1.3) ei piisanud, sest kõik 11 konnektorit olid eraldi real. **Parandus (versioon 1.5)**: kui ka ühe pingi ja puhvriga ei mahu, on konnektorite kohta üks koondrida. Kuue varasema näidise kokkuvõte (nii piiriga kui ilma) on bitt-täpselt sama mis 1.4-s (võrreldi HEAD-koodiga); test 1.3/1.5.
5. Generaatori esimene versioon pani suunanooled ka ringi kaartele; dokumentatsiooni joonise tööriist (`LayoutSvg`) joonistab noole lahtri keskele, mis kaarel jääb rajast kõrvale. Kaartelt noolte eemaldamine mudelit ei muuda (lõigul on nool sirgel).

**Brauseris** (no-store server): Load-nimekirjas „Mootoriosade tehas (32 pinki)“; redaktoris „kontroll korras“; animaator mõlemas välimuses (kaasaegne kerib ja suumib, mudel ei mahu tervikuna ekraanile); EGA kokkuvõte (M → lõpp) on 19 real, nupud nähtaval, rida „konnektoreid 11, ülekandeid kokku 379“.

**Mida see EI kontrolli:** `/v1/` saiti enne tag'i `v1.5` – näidis tuleb `main`-ist, kood tag'ist, seega push ja tag `v1.5` tuleb teha koos (muidu näitaks `/v1/` uut näidist 1.4 koodiga, mille EGA kokkuvõte ei mahu).

# Etapp 14: Akustiliste kabiinide tehas (tarkvara 1.5)

Kaheksas näidis `models/kabiin.fms.json` (commit `695a9e6`, nimekirjas `models/index.json`) – päris ettevõtte kirjelduse järgi. Erinevalt varasematest näidistest ei ole see tehtud avalike allikate ja hinnangute põhjal, vaid **ettevõtte esindaja suulise kirjelduse ja joonise** järgi (andmed 2026-12-03). Mudelifail tehti ajutise generaatoriga; repos on ainult tulemus. Tarkvara 1.5, koodi ei muudetud; `npm test` 225/225 (uus L4-test).

## Tehas ja andmed

Ettevõte toodab akustilisi kabiine. Kabiin pannakse kokku sandwichpaneelidest: **lagi, 4 erinevat seina (sh uksega esisein) ja põrand**. Paneeli koostamine: põhi → villamaterjal → küljed → vineer kruvitakse peale; üks töökoht teeb paneeli algusest lõpuni. Komponendid on komponentide laos, väikedetailid (kruvid, hinged) on töökohtade juures ette toodud.

| Mis | Andmed (suuline kirjeldus) | Mudelis |
|---|---|---|
| koostamise töökohad | 4, igaüks võib teha kõiki paneele; spetsialiseerimine (1 lagi, 2 külg, 1 põrand) on võimalik, praegu ei spetsialiseerita | K1–K4 universaalsed, operatsioon `koostamine (<paneel>)` |
| koostamise aeg | ~30 min paneeli kohta | **hinnang mõõtude järgi**: esisein (2,5 × 2,5 m, uks) 40 min, tagasein (2,5 × 2,5) 35 min, külgseinad, lagi, põrand (1,2 × 2,5) 25 min; kabiin kokku 175 min; ± 10 %, kolmnurkne |
| tüübi vahetus | ~10 min | `SetupTime` 600 s (häälestus operatsiooni nime vahetusel) |
| lõppkoostamine | ~2 h kabiini kohta, 1 kabiin korraga, ~30 % kabiinidest (lähedased tarned); ülejäänud tarnitakse paneelidena | LK: 20 min paneeli kohta (lihtsustus, vt leid 1) |
| transport | 4 käru, 1 paneel kärul, 10 m/min, peale- ja mahalaadimine 2 min | diskreetne rada, ühesuunaline ring, 4 käru, 16,67 cm/s, `LoadTime` 120 s |
| kaugused | ladu → töökohad ~30 m, töökohtade vahe ~5 m, töökohad → lõppkoostamine ~50 m, lõppkoostamine → ladu ~50 m | metrokaart (`EdgeLengths`): 30 / 5 / 5 / 5 / 50 / 2 / 2 / 46 m, ring 145 m |
| tööpäev, eesmärk | 8 h; 8–10 kabiini päevas; töökohad ühtlaselt ~80 % koormatud, tsükliaeg minimaalne | tellimus 10 kabiini (3 lõppkoostamisega + 7 tarnet), ülempiir 16 h |

Muud mudeli väärtused on **hinnangud**: töökohale laadimine 60 s, puhvrid K-de juures 2 kohta, LK juures 6, valmisladu (`ToCS`) 80 kohta, `Kl` 0,6, `Scale` 250.

## Mudel

Ruudustik 17 × 9. Ring päripäeva: komponentide ladu (`FromCS`) vasakul, K1–K4 ülemisel real, lõppkoostamine (LK), valmisladu (`ToCS`) ja väljund (`SysOut`) alumisel real. Ring läbib kõiki töökohti, nii et transport on võimalik iga kahe töökoha vahel (kirjelduse nooled K ↔ K); kahesuunalist ringi ei tehtud (T-1).

**12 tüüpi**: iga paneel kahes variandis – „(kabiin)“: koostamine → lõppkoostamine → väljund; „(tarne)“: koostamine → väljund. Neli seina on eraldi tüübid ka päriselt; nii tuleb vahekord 1 lagi : 4 seina : 1 põrand tüüpide arvust. Tellimus: kabiini tüüpidel `Batch` 3, tarne tüüpidel 7 → 60 paneeli. Vaikimisi `Sim.EndMode` = Partiid lõpuni, `Sim.OrderSequence` = Partii järjest.

## Tulemused (seemned 1–10, invariandid igal sekundil kõigil seemnetel – ummikuid ja parkimisi 0)

| Variant | Aeg / valmis | K töötlemine | K häälestus | K rakendatus | LK | tsükliaeg |
|---|---|---|---|---|---|---|
| **tellimus 10 kabiini, Partii järjest** (näidis) | **10,67 h** (10,35–11,00), 60 / 60 | 69 % | 9 % | 83 % | 62 % | 138 min |
| tellimus 10 kabiini, Segamini | 11,32 h (11,11–11,45) | 64 % | 21 % | 90 % | 59 % | 143 min |
| tellimus 8 kabiini (2 + 6), Partii järjest | 8,78 h (8,58–8,98) | 67 % | 11 % | 83 % | 50 % | 139 min |
| Kellani 8 h, Partii järjest | 40,2 paneeli (40–41) ≈ 6,7 kabiini | 74 % | 10 % | 89 % | 58 % | 144 min |
| Kellani 8 h, Segamini | 36,3 paneeli (36–37) ≈ 6,0 kabiini | 65 % | 23 % | 93 % | 83 %* | 154 min |
| Tehas tühjaks (8 h + lõpetamine), Partii järjest | lõpp 10,49 h, kokku 54 paneeli | 74 % | 10 % | 89 % | 58 % | 141 min |

\* Segamini toob kõiki tüüpe võrdselt (11c leid 2, DISAIN.md 20.2), seega läheb lõppkoostamisse 50 % paneelidest, mitte 30 % – Kellani + Segamini ei vasta tehase vahekorrale (T-31).

Käru: koormaga 34 %, tühjalt ~37 %, laadib ~12 %, ootab tsooni taga ~15 % (eesoleva käru laadimine). Arvutusaeg 8 h ~0,3 s.

**Käsitsi arvutatud ülempiir.** Paneel keskmiselt 1750 s = 29,2 min + töökohale laadimine 2 × 60 s → **31,2 min**.

| Küsimus | Arvutus | Tulemus | Simulatsioon |
|---|---|---|---|
| 10 kabiini (60 paneeli) | 60 × 31,2 / 4 = 468 min K kohta + häälestus Partii järjest ~6 × 10 min | ≥ **8,8 h** | 10,67 h |
| 8 kabiini (48 paneeli) | 48 × 31,2 / 4 = 374 min = **78 %** 8 h-st | eesmärk „8 kabiini, ~80 %“ on arvutuslikult piiril | 8,78 h |
| 8 h, Segamini | tüüp vahetub peaaegu iga paneeli järel: 31,2 + 10 = 41,2 min → 4 × 480 / 41,2 | ≤ 46,6 paneeli ≈ 7,8 kabiini | 36,3 paneeli |
| spetsialiseeritud 1-2-1 | seinad (40 + 35 + 25 + 25 + 4 × 2) / 2 töökohta = 66,5 min kabiini kohta K2–K3-l; lagi, põrand 27 min | ≤ 7,2 kabiini 8 h, K1 ja K4 ~40 % | (katse) |
| transport | 60 paneeli × (2 laadimist × 2 min + sõit ~145 m / 10 m/min ≈ 14,5 min) / 4 käru | ~280 min käru kohta (~43 % 10,7 h-st) | koormaga + laadib ~46 % |

Simulatsioon jääb ülempiiri alla. Vahe (~1,9 h) on seletatav: kärud ootavad ühesuunalisel ringil üksteise taga ja paneel ootab töökoha juures käru (tsükliajast ootamine 59 %), viimased kabiinipaneelid lõpetatakse LK-s pärast koostamist.

## Kitsaskohad (seemned 1–10, tellimus 10 kabiini, Partii järjest)

| Muudatus | Aeg | Märkus |
|---|---|---|
| näidis | 10,67 h | |
| kiirus 20 m/min | **9,51 h** | K töötlemine 77 %, rakendatus 93 % – suurim mõju |
| 6 käru | 10,31 h | |
| 3 käru | 11,39 h | |
| häälestus 0 | 10,02 h | |
| K puhver 3 kohta | 10,01 h | |
| `Kl` 0,4 | 11,21 h | |
| `Kl` 0,6 → 1,0 | sama | kasvab ainult tsükliaeg (138 → 211 min, Little'i seadus) |

Kitsaskoht on **transport** (aeglane kiirus, kärud ei saa mööduda), teisel kohal tüübivahetuse häälestus. Katsed: KATSED_V1.5.md K7.

## Leiud

1. **Lõppkoostamine on lihtsustatud.** Tarkvaras 1.5 ei ole koostamise operatsiooni (mitu detaili → üks toode); LK töötleb iga kabiinipaneeli eraldi 20 min ega oota, kuni kabiini komplekt on koos. Kabiini valmimise aeg ja LK ooteaeg ei ole usaldusväärsed; töökohtade koormus ja transport on. → T-27.
2. **Pooleli paneeli üleviimist teise töökohta ei saa modelleerida** – paneel on üks operatsioon; ka tükeldatud operatsioonid jääksid samasse pinki (DISAIN.md 5.2 p 5). Koormus ühtlustub ainult sihtkoha valikuga. → T-28.
3. **Kärud ei saa üksteisest mööda** (ühesuunaline ring, käru on punkt): ~15 % ajast ootab käru eesoleva laadimise taga. Päriselt lükkavad mehed kärusid vabalt – mudelis on transport tõenäoliselt kitsam. → T-29 (seotud T-1, T-21).
4. **Töötaja ja töökoht on üks** – ühiseid töötajaid ei saa modelleerida. → T-30.
5. **Tüüpide vahekord** tuleb ainult eraldi tüüpide, tellimuse või Partii järjest abil; Segamini Kellani-režiimis annab vale vahekorra. → T-31.
6. **Tüübivahetus on 10 min 30 min töö kohta**: Segamini kaotab sellega ~20 % K ajast; Partii järjest vähendab häälestuse 21 % → 9 % ja tellimuse aega 6 %. K4 tühimikku (partii võidab alles ~6× pikema häälestusega) see mudel ei täida, aga näitab, et ka lühike häälestus maksab, kui tüüp vahetub iga detaili järel.
7. Vastassuunalist voolu (K2 tühimik) siin ei ole – paneel tehakse ühes töökohas; ummiku vältimine on selles mudelis ainult kulu.

**Brauseris** (no-store server): Load-nimekirjas „Akustiliste kabiinide tehas“ (nimi mahub EGA aknasse); redaktoris „kontroll korras“; animaator mõlemas välimuses (kaasaegne – kogu tehas ühel ekraanil, EGA kerib); EGA kokkuvõte mahub ekraanile, nupud nähtaval; seeme 1: tellimus 60 / 60, aeg 11:00:08 – sama mis Node'is; konsoolis vigu pole.

**Mida see EI kontrolli:** tööaegade vastavust tehasele (paneelide ajad on hinnatud mõõtude järgi, ülejäänu suuline); kabiini tasemel ajakava (leid 1); spetsialiseerimist ja muid variante (KATSED_V1.5.md K7); `/v1/` saiti pärast pushi (mudel `main`-ist, kood tag'ist `v1.5`).
