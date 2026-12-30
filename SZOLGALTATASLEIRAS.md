# Szolgáltatásleírás — Fundraiser One és Fussuk Össze

Változat: **r2026.12.30-3** · commit `2354099` · 2026-12-30

> Ez a dokumentum az Általános Szerződési Feltételek (ÁSZF) része: azt írja le, hogyan működik ma a szolgáltatás. Minden éles
> kiadással frissül, és csak a ténylegesen működő funkciókat tartalmazza. A „Vállalt működés” pontok állandó azonosítójúak.

A Solution One egy kódbázison és egy adatbázison két terméket üzemeltet:

- **Fussuk Össze** (`fussukossze.hu`) — futóversenyek köré szervezett P2P (ismerős az ismerősnek) adománygyűjtés: a futók a saját ismerőseiktől gyűjtenek egy szervezet javára. Csak eseti adomány. **A Fussuk Össze a Fundraiser One appja** („Fussuk Össze powered by Fundraiser One”, ): a gyűjtőszervezet Fundraiser One-szervezet bármely szinten, egy belépéssel, egy ÁSZF-fel és egy díjszabással; a futók és a nyilvános oldalak a `fussukossze.hu`-n maradnak.
- **Fundraiser One** (`fundraiserone.hu`) — a szervezetek támogatói nyilvántartása és marketingje (CRM + levelezés), a Salesforce Nonprofit mintájára; eseti és rendszeres adomány, journey-k, riportok, adatbetöltés. Szintjei: Start · Grow · Pro.

A közös mag: a szervezetek és felhasználók, a fizetés (Stripe), az adományoldalak, a hozzájárulás-kezelés és a levélküldés. Minden adat egy szervezethez tartozik, és más szervezet nem láthatja.

## Adomány és gyűjtés

### Eseti adományozás és adományoldalak

Az adományoldal a szervezet saját, nyilvános oldala, ahol bárki egyszeri adományt adhat kártyával. Az oldal a szervezet arculatát viseli (logó, színek, kép, szöveg). A címe `adomanyom.hu/<szervezet>`, kiemelt ügyfélnél saját aldomain (pl. `barkatabor.adomanyom.hu`). A fizetés a Stripe-on megy, a pénz a szervezet saját Stripe-fiókjába érkezik, a platform jutalékát a Stripe forrásnál levonja. Fizetés után az adomány automatikusan bekerül a szervezet nyilvántartásába, és az adományozó köszönőlevelet kap.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Adományozó** | Megnyitja az oldalt, kiválaszt egy összeget (vagy beír egyet), megadja a nevét és az e-mail-címét, elfogadja az ÁSZF-et, és kártyával fizet. Belépni nem kell. |
| **Szervezeti admin** | Szerkeszti az adományoldalait — azt, amit a sablon megenged (alapból a bevezető szöveget és a láblécet), és az elrendezést. A beérkezett adományokat a Támogatások listában látja. |

**Vállalt működés**

- `ESETI-AC-01` A legkisebb eseti adomány 1 000 Ft
- `ESETI-AC-02` Online adományt csak nyitott gyűjtésű, aktív szervezet fogadhat
- `ESETI-AC-03` Csak közzétett és aktív oldalon lehet fizetni
- `ESETI-AC-04` Karbantartás alatt nem indul fizetés
- `ESETI-AC-05` A pénz a szervezet saját Stripe-fiókjába megy
- `ESETI-AC-06` A platform jutaléka eseti adománynál az összeg 5%-a, ÁFA nélkül; az ÁFA a mindenkori kulcs szerint kerül rá (az alanyi adómentesség alatt nincs ÁFA)
- `ESETI-AC-07` Minden adomány a szervezethez tartozik
- `ESETI-AC-08` A köszönőlevél
- `ESETI-AC-09` A hozzájárulásokat a rendszer naplózza
- `ESETI-AC-10` Az adományozó nem lesz automatikusan külön „személy” a platformon
- `ESETI-AC-11` A szervezet által írt szöveg (bevezető, oldal-szöveg, lábléc) csak tisztítva jelenik meg
- `ESETI-AC-12` A nem közzétett (vagy inaktív) oldal előnézetét csak a szervezet adminja és a platform admin látja, bejelentkezve
- `ESETI-AC-13` Fizetés után csak a platform saját oldalaira lehet visszatérni
- `ESETI-AC-14` Termék-kapu az FR1 nyilvános felületén
- `ESETI-AC-15` Letiltott címre a köszönőlevél nem megy ki
- `ESETI-AC-17` Jegyvásárlás nem adomány
- `ESETI-AC-18` Név nélkül csak a nyilvános adomány-adat olvasható

### Rendszeres adomány

A rendszeres adomány havi kártyás megbízás, amit az adományozó a szervezet adományoldalán indít. A Stripe-on **előfizetésként** fut: a Stripe havonta magától terheli a kártyát, a mi rendszerünk pedig minden sikeres terhelést külön támogatásként rögzít. A megbízás a nyilvántartásban **vállalás** néven szerepel. Az adományozó e-mailben visszaigazolást kap egy lemondó linkkel, amivel belépés nélkül bármikor lemondhatja. A platform jutaléka 10%, és a Stripe a terheléskor vonja le.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Adományozó** | Az adományoldalon a „Havi rendszeres” lehetőséget választja, megadja az összeget és az adatait, és kártyával fizet. A levelében kapott linkkel le is mondhatja. Belépni nem kell. |
| **Szervezeti admin** | Az adományoldal típusánál beállítja, hogy legyen-e havi lehetőség, és megadja a havi összeg-javaslatokat. A vállalásokat a Fundraising app **Vállalások** fülén látja; a Fussuk Össze appban rendszeres-adomány lista nincs. Plakáthoz QR-kódot tölt le a **QR-kódjaim** fülön. |

**Vállalt működés**

- `RENDSZERES-AC-01` A legkisebb havi összeg 1 000 Ft
- `RENDSZERES-AC-02` Ugyanazok a kapuk, mint az eseti adománynál
- `RENDSZERES-AC-03` Minden környezetben csak a szervezet kész Stripe-fiókjával működik
- `RENDSZERES-AC-04` A jutalék 10%, ÁFA nélkül; az ÁFA a mindenkori kulcs szerint kerül rá (az alanyi adómentesség alatt nincs ÁFA)
- `RENDSZERES-AC-05` Minden sikeres terhelés külön támogatás
- `RENDSZERES-AC-06` Egy terhelés csak egyszer rögzül
- `RENDSZERES-AC-07` Lemondott vállalás nem válik újra aktívvá
- `RENDSZERES-AC-08` A lemondó link nem jár le
- `RENDSZERES-AC-09` A visszaigazoló és a lemondó levél tranzakciós
- `RENDSZERES-AC-10` A megbízás után csak a platform saját oldalaira lehet visszatérni
- `RENDSZERES-AC-11` A rendszeres adomány az FR1 jogosultsága
- `RENDSZERES-AC-12` Termék-kapu a megbízás indításakor
- `RENDSZERES-AC-13` A megbízás a szervezet saját fiókján jön létre (direct charge)
- `RENDSZERES-AC-16` A kártyafrissítő link
- `RENDSZERES-AC-17` A lemondás-visszaigazoló Fundraiser One-szervezetnél a szervezet nevében megy
- `RENDSZERES-AC-18` A szervezeti admin a vállalás lapján lemondhatja a platformon futó rendszeres támogatást
- `RENDSZERES-AC-19` A lemondás napja és a „meddig él” külön látszik
- `RENDSZERES-AC-20` A köszönőoldal a lemondó linkre utal

### P2P: verseny, futó, csapat

A P2P (peer-to-peer, „ismerős az ismerősnek”) gyűjtésben nem a szervezet kér közvetlenül, hanem a futói: mindenki a saját ismerőseitől gyűjt a szervezet javára, egy futóverseny köré szervezett kampányban. A `fussukossze.hu`-n minden versenynek, csapatnak és futónak saját nyilvános oldala van, folyamatjelzővel és „Támogatom” gombbal. A támogató kártyával fizet; a pénz a szervezet Stripe-fiókjába megy, az adomány a futóhoz vagy a csapathoz kötődik. A futó (más néven nagykövet) a Futó Appban kezeli az oldalát, a linkjeit, és látja, mennyit gyűjtött. A Fussuk Össze csak eseti gyűjtés, rendszeres adomány itt nem jön létre. **A Fussuk Össze a Fundraiser One appja**: a szervezet Fundraiser One-szervezet (legalább Start-szinten), egy belépéssel a `fundraiserone.hu`-n; a futók és a támogatók felé a Fussuk Össze marad a versenymárka.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Támogató** | Megnyitja a futó vagy a csapat oldalát (gyakran rövid linkről), összeget vagy kilométert választ, megadja a nevét és e-mail-címét, kártyával fizet. Belépni nem kell. |
| **Futó (nagykövet)** | Meghívóval vagy csapattagként kerül egy versenyre; a Fundraiser Center fülön (a belső felületeken a „Futó” helyett „Fundraiser” a felirat; a nyilvános Fussuk Össze-oldalakon marad a „futó”) bekapcsolja és beállítja a versenyenkénti oldalát (cél, mottó, „Miért futok?”); a linkjeivel gyűjt; a Támogatás Trackerben és az Adományok fülön követi az eredményt. |
| **Csapatkapitány** | Csapatot hoz létre, beállítja (név, leírás, cél), e-mailben tagokat hív meg. A kapitányság a csapathoz kötött kapcsolat, nem külön felhasználótípus. |
| **Gyűjtőszervezet admin** | A `fundraiserone.hu`-n lép be; a Fussuk Össze-appban (Charity App, a Fussuk Össze akcentusával) látja a futói és csapatai gyűjtését és a támogatásokat. |
| **Versenyszervező** | Nem felhasználó: a verseny leíró mezője, választólistából (BSI, Maratonman). |

### Kampányok és attribúció

Minden támogatás egy **forráshoz** kötődik (melyik adományoldalról, melyik versenyből jött), a forrás egy **csatornához** (Online, Utca, P2P, Közösségi…), a csatorna egy **kampányhoz**. Ez a háromszintű kampány-hierarchia. A Start-szinten minden kampány **automatikusan, a háttérben** jön létre, a szervezet nem szerkeszti; a Kampányok fülön olvasható listaként és rekord-lapként látja, a befolyt összeggel, a támogatók és az új kontaktok számával. A befolyt összeg és a támogatások száma pénzbeli: a természetbeni adomány nem számít bele, a kampány lapján külön „Természetbeni (becsült)” sorban látszik.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Szervezeti admin (FR1)** | A Fundraising app **Kampányok** fülén látja a szervezete kampányait; a kampány lapján a csatorna → forrás bontást. Szerkeszteni a Start és a Grow szinten nem tud; a **Pro**-szervezet saját kampányt is felvesz és szerkeszt, kampánytagot kezel (lásd lent, ). A **Közösségi gyűjtés** appban (Közösségi kampányok fül) saját közösségi kampányt hoz létre, szerkeszt, tesz közzé, zár le és nyit újra. |

A Kampányok fül a Fundraising appban van (a Feladataim után, a Riportok előtt), és a szervezeti admin szerepkörnek és a platform adminnak látszik. A **Közösségi gyűjtés** app (egyetlen füllel: Közösségi kampányok) szintén a Fundraiser One-termékű szervezet adminjának és a platform adminnak nyílik meg; a Data Import és a Platform Support a menüben egy hellyel hátrébb kerül. Az adatbázis a kampányokat csak a Fundraiser One-termékű szervezet adminjának (és a platform adminnak) adja ki; az automatikus kampányokat (Általános, verseny, közösségi) a felületről nem lehet átírni, azok a háttérfüggvényekből frissülnek; a Pro-szervezet saját kampányát és a kampánytagokat a szerver ellenőrzött függvényei írják (a Pro-kaput a szerver is ellenőrzi).

**Vállalt működés**

- `KAMPANY-AC-01` Minden támogatás forráshoz kötődik
- `KAMPANY-AC-02` A pillanatkép a beíráskor rögzül, és csak üres pillanatképet tölt: ha az oldalt átnevezik vagy archiválják, a múltbeli támogatás a helyén marad
- `KAMPANY-AC-03` Adományos adományoldal csatornája nem változtatható
- `KAMPANY-AC-04` Közösségi oldal csak eseti adományt fogad
- `KAMPANY-AC-05` A számok (befolyt, támogatások száma, támogatók, új kontakt) csak a teljesült támogatásokból számolnak
- `KAMPANY-AC-06` A forrás szándéka (Aim) zárt lista: Akvizíció, Lead-konverzió, Upgrade, Reaktiváció, Retention, Nincs megadva
- `KAMPANY-AC-07` A Start szinten nincs szerkesztés, saját kampány, költség és szándék × eredmény mátrix — ezek Pro-tartalmak
- `KAMPANY-AC-08` A közösségi kampány története és hírei csak tisztítva jelennek meg
- `KAMPANY-AC-10` Az adakoznijo.hu szervezeteknek szóló oldala
- `KAMPANY-AC-11` Saját kampány (Pro)
- `KAMPANY-AC-12` Kampánytag
- `KAMPANY-AC-13` „Kampányhoz adás” csak Pro
- `KAMPANY-AC-14` Egyedi slug az adakoznijo.hu-n
- `KAMPANY-AC-15` Esemény a saját kampányban (Pro)
- `KAMPANY-AC-16` Minden esemény kampány

### Rendezvények és jegyek (Fundraiser One)

A rendezvény a magyar civil fundraising egyik fő bázisépítő formája. A **Rendezvények** app az FR1-ben eseményt, jegytípusokat, regisztrációt és jegyvásárlást ad: a résztvevők online jegyet vesznek vagy ingyen regisztrálnak, és mindenki a CRM-be kerül. A jegy **nem adomány**: nem számít a támogatások és a fundraising-összegek közé. Minden esemény **kampány is**: automatikus kampányt kap a „Rendezvény” csatornán, Pro-ban a szervezet saját kampányába tehető.

**Kik használják**

- **A szervezet adminja** (Start, Grow, Pro): eseményt hoz létre, jegytípusokat és kérdéseket ad meg, közzétesz, résztvevőket kezel.
- **A platform admin:** minden szervezet rendezvényét látja (támogatás).
- **A résztvevő és a vásárló:** a nyilvános eseményoldalon regisztrál vagy jegyet vesz.

**Vállalt működés**

- `ESEMENY-AC-01` Minden szinten, Pro-többlettel
- `ESEMENY-AC-02` Az esemény
- `ESEMENY-AC-03` Jegytípusok és keret
- `ESEMENY-AC-04` Regisztrációs kérdések
- `ESEMENY-AC-05` Ingyenes regisztráció
- `ESEMENY-AC-06` Csoportos és céges rendelés
- `ESEMENY-AC-07` Online és hibrid esemény
- `ESEMENY-AC-08` Naptár és emlékeztető
- `ESEMENY-AC-09` Résztvevőlista, export, jelenléti ív
- `ESEMENY-AC-10` Lemondás és visszatérítés
- `ESEMENY-AC-11` Bemutatóvideó
- `ESEMENY-AC-12` Saját nyilvános cím
- `ESEMENY-AC-13` Napi összesítő levél
- `ESEMENY-AC-14` A Rendezvények app
- `ESEMENY-AC-15` Agent- és keresőbarát eseményoldal
- `ESEMENY-AC-16` Gépi változat és indexelés
- `ESEMENY-AC-17` A rendelés és a regisztráció korlátos
- `ESEMENY-AC-18` A visszaigazolás nem hordoz idegen üzenetet
- `ESEMENY-AC-19` Egy szervezet eseménye nem tartja fel a többiek leveleit

### Lead-oldalak

A lead-oldal a szervezet saját, nyilvános oldala, ahol nem pénzt, hanem **jelentkezést** gyűjt: hírlevél-feliratkozást, program-érdeklődést vagy önkéntes-jelentkezést. A „lead” a szakmában azt az érdeklődőt jelenti, aki megadta az elérhetőségét és hozzájárult a megkereséshez, de még nem támogató. Az oldal címe `egyuttazugyert.hu/<oldal-cím>`, a szervezet arculatával. A beküldés után az érdeklődő a szervezet nyilvántartásába kerül kontaktként, a hozzájárulása naplózódik, visszaigazoló levelet kap, és a szervezet journey-je (automatikus levélsorozata) elindulhat.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Érdeklődő** | Megnyitja az oldalt (linkről, QR-kódról, közösségi posztból), kitölti az űrlapot, elfogadja a hozzájárulást, beküldi. Belépni nem kell. |
| **Szervezeti felhasználó (Fundraiser One)** | Marketing app → Lead-oldalak fül: létrehoz, szerkeszt, klónoz, töröl, aktivál; előnézeti linket és QR-kódot készít. A beérkezett jelentkezőket a Kontaktok között látja. |

Csak `fussuk_ossze` csomagú szervezetnél a menüpont helyén ez áll: „A Lead-oldalak a Fundraiser One csomag része. Ha szeretnéd használni, vedd fel velünk a kapcsolatot.”

**Vállalt működés**

- `LEAD-AC-01` Csak aktív oldal fogad beküldést
- `LEAD-AC-02` Hozzájárulás nélkül nincs beküldés
- `LEAD-AC-03` Telefonszám csak külön hozzájárulással
- `LEAD-AC-04` Visszaélés-védelem
- `LEAD-AC-05` A beküldés megváltoztathatatlan
- `LEAD-AC-06` A kontakt a lead-oldal szervezetéhez
- `LEAD-AC-07` Karbantartás alatt a beküldés szünetel
- `LEAD-AC-08` Az oldal-cím
- `LEAD-AC-09` Termékkapu
- `LEAD-AC-10` A lead-oldal szövege és lábléca védett
- `LEAD-AC-11` A köszönőoldal „vissza az oldalra” gombja
- `LEAD-AC-12` Nyilvános termék-kapu
- `LEAD-AC-13` A marketing-feliratkozás a beküldéskor él
- `LEAD-AC-14` A lead-kérdőív válaszai exportálhatók
- `LEAD-AC-15` A Program-érdeklődés kérdésnél egyszerre több érték is bejelölhető
- `LEAD-AC-16` A sorozatra feliratkozás a beküldéskor él
- `LEAD-AC-17` A beküldés után a választott sorozat szerinti üdvözlő journey indul
- `LEAD-AC-18` A hírlevél-kártya nem ígér gyakoriságot
- `LEAD-AC-19` Rövid link a lead-oldalhoz
- `LEAD-AC-20` A robotvédelem hiba után újraindul
- `LEAD-AC-21` Az új oldal webcíme az oldal nevéből jön
- `LEAD-AC-22` Szervezetenkénti cím
- `LEAD-AC-23` A régi cím átirányít
- `LEAD-AC-24` Visszaigazoló levél „Nem én iratkoztam fel” linkkel
- `LEAD-AC-25` A lead-levelek linkjei a szervezet lead-címére mutatnak
- `LEAD-AC-26` Több választásnál minden választott sorozat üdvözlő journey-je elindul
- `LEAD-AC-27` Szervezet a hírlevél- és a Műhely-oldalon
- `LEAD-AC-28` A lead mindig Céghez kerül, a duplikátumról az admin feladatot kap

### Fizetés, Stripe és jutalék

Minden online adomány a **Stripe**-on megy át. A szervezet a platformból indítva kap egy hozzá kapcsolt Stripe-fiókot (**Stripe Connect**), és a fizetés **közvetlenül ezen a fiókon** fut (Stripe-nyelven „direct charge”): a pénz eleve a szervezeté, a Stripe díját, a vitát és a veszteséget is a szervezet viseli. A platform jutaléka (eseti 5%, rendszeres 10%) a fizetéskor automatikusan levonódik, ezt a Stripe „application fee”-nek hívja. A fizetés után a Stripe értesíti a rendszert (ez a **webhook**), és a rendszer ebből rögzíti az adományt. A szervezeteknek **szintjük** van (Start, Grow, Pro; ): a Start szinten él a fenti százalékos jutalék, a Grow és a Pro szinten nincs jutalék a fizetéskor, helyette adományonként fix díjtételt jegyez fel a rendszer (lásd a „Szint és díjtétel” részt). Havi jutalék-összesítő levél ma nincs: a jutalékot a Stripe mutatja.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Adományozó** | A Stripe fizetőoldalán kártyával fizet. A kártyaadata nem kerül a mi rendszerünkbe. |
| **Szervezeti admin** (a munkatárs nem) | A kezdőlap bevezető lépései között összekapcsolja a szervezet Stripe-fiókját („Kapcsold össze a Stripe fizetési fiókot”). Utána a Stripe saját felületén látja a befizetéseit és a kifizetéseit. |
| **Solution One (könyvelés)** | Számlázási funkció ma nincs a rendszerben; a jutalék a Stripe-ban látszik. |

**Vállalt működés**

- `FIZETES-AC-01` Jutalék: Start szinten eseti 5%, rendszeres 10%, ÁFA nélkül (az ÁFA a mindenkori kulcs szerint kerül rá; az alanyi adómentesség alatt nincs); Grow és Pro szinten nincs jutalék, helyette adományonként 200 Ft (importnál 20 Ft) díjtétel-bejegyzés
- `FIZETES-AC-02` A jutalék forrása a kód
- `FIZETES-AC-03` Kerekítés
- `FIZETES-AC-04` A jutalék a fizetés indításakor befagy
- `FIZETES-AC-05` A legkisebb adomány 1 000 Ft
- `FIZETES-AC-06` Kész Stripe Connect-fiók nélkül nincs online fizetés, egyik környezetben sem
- `FIZETES-AC-07` Online fizetés csak nyitott gyűjtésnél
- `FIZETES-AC-08` Karbantartás alatt nem indul fizetés
- `FIZETES-AC-11` Kártyaadat nem tárolódik nálunk
- `FIZETES-AC-12` A Stripe-fiók kezelése admin-szintű
- `FIZETES-AC-13` A Stripe-fiók a szervezethez kötött
- `FIZETES-AC-14` Fizetés után csak a platform oldalaira lehet visszatérni
- `FIZETES-AC-16` Kapcsolt fiók eseménye csak a saját szervezetére hathat
- `FIZETES-AC-17` Kapcsolt fiók checkout-eseménye csak a platform aláírásával fogadható el
- `FIZETES-AC-18` Egy ügyfél, egy díj: a díj minden csatornán a szervezet szintjéből
- `FIZETES-AC-23` Jegyfizetés a szervezet fiókján
- `FIZETES-AC-24` A webhook jegy-ága
- `FIZETES-AC-25` Radar-tájékoztató a Stripe-lépésnél
- `FIZETES-AC-26` Az adomány célját a támogató választja
- `FIZETES-AC-27` Csak kifizetett, forintos fizetés könyvelődik
- `FIZETES-AC-28` Összeghatár és indítási korlát
- `FIZETES-AC-29` A fizetés nem írja át más adatát
- `FIZETES-AC-30` Egyidejű értesítés, egy támogató
- `FIZETES-AC-31` A támogató üzenete nem megy a Stripe-hoz
- `FIZETES-AC-32` A kampányjelölés hossza korlátos

## Támogatói nyilvántartás (Fundraiser One)

### Kontaktok és CRM (Fundraiser One)

A Fundraiser One a szervezet támogatói nyilvántartása, a Salesforce NPSP mintájára. Az alapegység a **kontakt**: egy ember a szervezet nyilvántartásában. Egy ember egy szervezetnél egy kontakt (az e-mail-cím szerint); ha két szervezethez is kötődik, két külön kontakt, amelyeken a szervezetek nem osztoznak. A kontakt magától jön létre adományból, lead-oldalról, hírlevél-feliratkozásból vagy betöltésből (importból); kézzel is felvehető (magánszemély vagy szervezet, e-mail nélkül is; **). A „Fundraising” app fülei: **Kontaktok**, **Lehetőségek**, **Támogatások**, **Vállalások** (rendszeres adományok), **Feladataim**, **Riportok**, **QR-kódjaim**, **Adományoldalak**, **Szakaszok**. Az alap CRM (lehetőség, feladat, kézi támogatás és vállalás) a Start csomag része.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Szervezeti admin** (Fundraiser One termékkel) | Látja a saját szervezete kontaktjait, támogatásait és vállalásait, szűr, nézetet vált, XLSX-be exportál, és megnyitja a kontakt-lapot. |
| **Adományozó, érdeklődő** | Nem használja a felületet; az ő cselekvése (adomány, beküldés, leiratkozás) hozza létre és frissíti a kontaktját. |

**Vállalt működés**

- `KONTAKT-AC-01` Egy ember = egy kontakt szervezetenként
- `KONTAKT-AC-02` Más szervezet kontaktja nem látható
- `KONTAKT-AC-03` A donor nem kontakt
- `KONTAKT-AC-04` A Lead állapot, nem külön objektum
- `KONTAKT-AC-05` Az „Elmaradt” küszöb
- `KONTAKT-AC-06` Az „Összes adomány”
- `KONTAKT-AC-07` Az eredet az első érintés
- `KONTAKT-AC-08` Teszt-kontakt
- `KONTAKT-AC-09` A rekord-lap címe a Record ID
- `KONTAKT-AC-10` Fussuk Össze-n a kontakt csak megtekinthető
- `KONTAKT-AC-11` Az üzleti dátum a teljesülés napja
- `KONTAKT-AC-12` A platformos rekord Lakossági adomány, nyílt végű, Stripe-os
- `KONTAKT-AC-13` Kézi rekordot csak a szervezet Fundraiser One-os felhasználója (Admin és Munkatárs szint egyaránt: a jogosultság a „szervezeti felhasználó” státuszra épül) vagy a platform admin kezelhet
- `KONTAKT-AC-14` Kézi rekord kontaktja a rekord szervezetéé
- `KONTAKT-AC-15` A név bontása vezeték- és keresztnévre
- `KONTAKT-AC-16` Duplikátum-jelöltek, összevonás és visszaállítás
- `KONTAKT-AC-17` A részletes oldal lekérdezési hibánál hibaüzenetet mutat, nem a »nem található« szöveget
- `KONTAKT-AC-18` Két kontakt összevonásakor a Program-érdeklődés választásainak uniója marad meg a megtartott kontakton
- `KONTAKT-AC-19` Természetbeni adomány (Pro)
- `KONTAKT-AC-20` A szakaszmentés egy lépés
- `KONTAKT-AC-21` Résztvevő a CRM-ben
- `KONTAKT-AC-22` Létrehozás a választóból
- `KONTAKT-AC-23` Az Új kontakt lehetőség a választóban gépelés nélkül is látszik
- `KONTAKT-AC-24` A Törzsadat kártya olvasható
- `KONTAKT-AC-25` Minden duplikátum-jelölt elérhető
- `KONTAKT-AC-26` Kontakt törlése
- `KONTAKT-AC-27` Lehetőség, Támogatás, Vállalás törlése
- `KONTAKT-AC-28` A törölt kontakt hozzájárulás-naplója
- `KONTAKT-AC-29` A kiküldött levél előnézete
- `KONTAKT-AC-30` A kontakt Cégei és kapcsolt rekordjai egy helyen, a Kapcsolódó fülön
- `KONTAKT-AC-31` Közös támogatónál csak a sajátját látja a szervezet
- `KONTAKT-AC-32` Kontakt kívülről közvetlenül nem írható

### Cégek (Fundraiser One)

A **Cég** (a Salesforce Accountja) a szervezet támogatói közül a vállalat, alapítvány, egyesület vagy állami szerv. A Cég maga nem kap levelet; a kapcsolata a **kontaktjain** át él (Cég-kapcsolat). A lehetőség, a kézi támogatás és a kézi vállalás **kontakthoz vagy céghez** köthető; az online adomány mindig kontakthoz köt. A Cég a korábbi „Szervezet” kontakt-fajtát váltja.

**Vállalt működés**

- `CEG-AC-01` A Cég a szervezeté
- `CEG-AC-02` Cég-kapcsolat szereppel
- `CEG-AC-03` Kontakt vagy cég
- `CEG-AC-04` Összesítő
- `CEG-AC-05` Átköltöztetés
- `CEG-AC-06` Duplikátum
- `CEG-AC-07` A Cég levelet nem kap
- `CEG-AC-08` Elsődleges kapcsolattartó
- `CEG-AC-09` Automatikus kontakt a lehetőségen
- `CEG-AC-10` Cégek fül a belső CRM-ben
- `CEG-AC-11` Az Új cég lehetőség a választóban gépelés nélkül is látszik
- `CEG-AC-12` A cég lapja két egyenlő oszlopban mutatja az adatokat és a kapcsolódó listákat
- `CEG-AC-13` Fájlok a Cég lapján, a rekord láthatóságával
- `CEG-AC-14` A duplikált Cég egy lépésben összevonható, semmi nem vész el
- `CEG-AC-15` A tévedésből létrejött Cég törölhető
- `CEG-AC-16` A duplikált Cég látszik a listán és a Cég lapján
- `CEG-AC-17` Az űrlapról érkezett cég-kapcsolatot te fogadod el

### Partnerportál (Fundraiser One)

A partnerek a szervezet FR1-ében saját fiókkal, egy saját **Partner CRM** appban dolgoznak: böngészik és foglalják a Cég-készletet, vezetik a saját pipeline-jukat, a saját címükről 1:1 levelet küldenek, és a saját foglalású Cégükről 1% jelentést készíttetnek Feritől (a szervezet Feri-keretéből, napi 5 futás). A szervezet adományozói, journey-i, beállításai és saját leadjei rejtve maradnak előlük: **alapból semmit nem látnak** (default-deny, SZEREPKOR-AC-32), csak amit egy partner-szabály kifejezetten megenged.

**Kik használják**

- **Partner:** a Partner CRM app (`/partner`), a szervezet címén. Feri app, Feri-cset és Beállítások nincs.
- **A szervezet adminja:** meghívja a partnert (Felhasználók, „Partner” szint), megadja a feladó címét, letilthatja és visszaengedheti (Beállítások › Szervezet › Felhasználók); a Cég lapján látja a foglalási előzményt, és kioszthatja a foglalást egy partnernek; a Partnerek listáján látja a partnerek riportjait és a levelek metaadatát (időpont, partner, Cég, állapot; a tárgyat és a törzset nem). A munkatárs a partnerek listáját és a Cég foglalási előzményét látja, de nem kezeli; a Partnerek riportját a szervezet adminja látja.

**Vállalt működés**

- `PARTNER-AC-01` A partner böngészi és szűri a Cég-készletet
- `PARTNER-AC-02` A partner lefoglalja, akit megkeres; a többiek látják, ki és meddig
- `PARTNER-AC-03` A foglalás magától lejár, ha nem dolgoznak rajta
- `PARTNER-AC-04` Megnyert, elutasított vagy lejárt foglalás, átlátható előzménnyel
- `PARTNER-AC-05` Minden foglalási lépés visszakövethető
- `PARTNER-AC-06` A bejövő érdeklődő a szervezeté, ha szabad
- `PARTNER-AC-07` A partner privát CRM-je: kontaktok, lehetőségek, feladatok
- `PARTNER-AC-08` A partner a saját címéről, a rendszerből ír a megkeresettnek
- `PARTNER-AC-09` Követhető partner-munka, partnerenként
- `PARTNER-AC-10` A partner saját címéről küld, a szervezet domainjén
- `PARTNER-AC-11` A szervezet kézzel is kioszthat leadet a partnernek
- `PARTNER-AC-12` A partner saját Claude-brainje egy sablonból indul
- `PARTNER-AC-13` A Szolgáltatásleírás géppel olvasható formában is elérhető

### Integrációk (Fundraiser One)

A szervezet külső rendszere (pl. egy weboldali kérdőív) **egy biztonságos belépési ponton** tud kontaktot, céget és egyedi mező-értékeket a CRM-be küldeni. Minden beküldés változtathatatlan tényként rögzül a forrásával és a nyers válaszaival, és `lead_created` eseményt ad, így journey indulhat rá. A végpont szervezetenkénti, visszavonható kulccsal hívható (`POST /functions/v1/integration-ingest`, `Authorization: Bearer fr1k_…`).

**Vállalt működés**

- `INTEG-AC-01` Csak érvényes kulccsal
- `INTEG-AC-02` Idempotens
- `INTEG-AC-03` Séma-ellenőrzés
- `INTEG-AC-04` Kontakt és cég a meglévő egyeztetéssel
- `INTEG-AC-05` A beküldés változtathatatlan tény
- `INTEG-AC-06` Minden hívás naplózva
- `INTEG-AC-07` Visszaélés-védelem
- `INTEG-AC-08` Kulcskezelés a Beállításokban
- `INTEG-AC-09` Integrációk lista
- `INTEG-AC-10` Forrásonkénti visszaigazoló levél
- `INTEG-AC-11` Csak Pro-szervezet
- `INTEG-AC-12` A felmérés kitöltője azonnal lehetőségként jelenik meg
- `INTEG-AC-13` Külső rendszer a szervezet adatait is frissítheti, lead nélkül
- `INTEG-AC-14` A Civil Tájoló naponta frissíti és bővíti a Cég-készletet
- `INTEG-AC-15` Az eltérő ÁFA-kódú adószám nem hoz létre duplikált Céget
- `INTEG-AC-16` Egyedi rekord írása integrációból

### Egyedi mezők és elrendezések (Fundraiser One)

A Pro-szervezet **saját mezőket** vehet fel a rekordjaira, fejlesztő nélkül: a Kontaktra, a Cégre, a Lehetőségre, a Támogatásra, a Vállalásra és a Kampányra, **egy és ugyanazon módon**. A mező a rekord-lap „További adatok” részén, a listák oszlopválasztójában, a szűrőben, a rendezésben és az exportban jelenik meg.

**Vállalt működés**

- `MEZO-AC-01` Csak Pro
- `MEZO-AC-02` Egy mechanizmus minden objektumra
- `MEZO-AC-03` Típus és érvényesítés
- `MEZO-AC-04` Változatlan kulcs és típus
- `MEZO-AC-05` Megjelenés
- `MEZO-AC-06` A fizetési út érintetlen
- `MEZO-AC-07` Elrendezés a szervezeti adminnak (Pro)
- `MEZO-AC-08` Visszaállítás alapra
- `MEZO-AC-09` A szűrő a szerveren is ismeri az egyedi mezőt
- `MEZO-AC-12` Objektum-kezelő minden szinten
- `MEZO-AC-13` Ezres tagolás
- `MEZO-AC-14` Teljes felirat a szerkesztőben
- `MEZO-AC-15` Hosszabb mező-magyarázat is olvasható
- `MEZO-AC-16` Az elgépelt mezőtípus javítható
- `MEZO-AC-17` Inaktivált mező törlése
- `MEZO-AC-18` Fokozat-létra kapcsolóval
- `MEZO-AC-19` A Tájoló-adatot a partner és a felhasználó nem rontja el
- `MEZO-AC-20` A hosszú mezőlistánál is kényelmes az elrendezés
- `MEZO-AC-21` A kétoszlopos szakasz második oszlopa is használható

### Egyedi objektumok (Fundraiser One)

A Pro-szervezet **saját objektumot** hozhat létre — például „1% év”, „Pályázat”, „Önkéntes alkalom”, „Szponzori csomag” —, saját mezőkkel és elrendezéssel, és **bármely más objektumhoz kapcsolhatja** egy **Hivatkozás** mezővel (Cég, Kontakt, Lehetőség, Támogatás, Vállalás, Kampány, Teljesítendő, Tagsági termék, Tagság, vagy egy másik egyedi objektum). A referencia a Salesforce custom object + lookup relationship; fő–részlet (master-detail) kapcsolat, roll-up és számított mező ebben a körben nincs.

**Vállalt működés**

- `OBJ-AC-01` Csak Pro
- `OBJ-AC-02` Objektum létrehozása
- `OBJ-AC-03` Mezők és elrendezés
- `OBJ-AC-04` Hivatkozás mezőtípus
- `OBJ-AC-05` Kapcsolt lista
- `OBJ-AC-06` Törlés és összevonás
- `OBJ-AC-07` Rekordlap és lista nézet
- `OBJ-AC-08` Mezőtörténet
- `OBJ-AC-09` Riport
- `OBJ-AC-10` Jogosultság és határ
- `OBJ-AC-11` Platform

### Tagság és fokozatok (Fundraiser One Pro)

**Tagság:** a szervezet tagsági és előfizetési termékeket ad (például „Éves tagság”, „Havi előfizetés”), a tagság egy kontakthoz vagy egy céghez kötődik, kezdettel és véggel; a státusz (Aktív · Lejár 30 napon belül · Lejárt · Lemondott) a dátumokból számolódik. A megújítás új tagságot hoz létre a folytatólagos dátummal. A tagdíj ma kézi támogatásként rögzül (online tagdíj: ).

A **támogatói fokozat** (a Salesforce Nonprofit Cloud „Level”-je) a kontaktot vagy a céget egy sávba sorolja egy kiválasztott szám alapján — például az elmúlt 12 hónap vagy a teljes időszak támogatásai, vagy egy saját szám- vagy pénzmező szerint (Bronz · Ezüst · Arany). A besorolást a rendszer számolja: éjszaka, és azonnal is, amikor a forrás változik. A rekord őrzi a jelenlegi és az előző fokozatot és a váltás idejét, minden váltás naplózódik.

**Vállalt működés**

- `FOKOZAT-AC-01` Fokozat-létra
- `FOKOZAT-AC-02` Előzmény
- `FOKOZAT-AC-03` A fokozat-létra határai
- `TAGSAG-AC-01` Tagsági termék
- `TAGSAG-AC-02` Tagság
- `TAGSAG-AC-03` Megújítás
- `TAGSAG-AC-04` Nincs online tagdíj

### Felhasználási célok és felosztás (Fundraiser One Pro)

A nagyobb alapítványok tudni akarják, hogy a pénz **mire** jött: melyik programra, alapra, célra, és mennyi szabadon felhasználható. A Salesforce Nonprofit Cloud mintáját (Gift Designation) követi: **Felhasználási cél** (a szervezet programjai, alapjai), **Felosztási szabály** (a Kampányon, a Lehetőségen és a Vállaláson megadott százalékos minta) és **Felosztás** (a támogatás tényleges sorai: cél, összeg, %). Csak annál a Pro-szervezetnél jelenik meg, amelyik bekapcsolja, mert a magyar szervezetek többségének nincs rá szüksége.

**Vállalt működés**

- `FCEL-AC-01` Csak Pro, alapból ki
- `FCEL-AC-02` Bekapcsolás és kikapcsolás
- `FCEL-AC-03` Cél-nyilvántartás
- `FCEL-AC-04` Felosztási szabály
- `FCEL-AC-05` Csak előre hat
- `FCEL-AC-06` Öröklési erősorrend
- `FCEL-AC-07` A fizetés nem akad el
- `FCEL-AC-08` A támogatás saját változása
- `FCEL-AC-09` Kézi felosztás
- `FCEL-AC-10` Összesítő
- `FCEL-AC-11` Riport, export, lista
- `FCEL-AC-12` A Pro-videóban

### Lehetőségek (Fundraiser One)

A lehetőségnek **rekordtípusa** van (a Salesforce Record Type mintájára). A típus mondja meg, kötelező-e a kontakt vagy a cég, mely **szakaszokon** megy végig (ez az **Útvonal** — külön Business Process nincs), és mely **választólista-értékek** választhatók benne. A Starton és a Grow-n egyetlen, rendszer-adta típus van: **„Általános”** (kontakt és cég is választható); a Pro-szervezet saját típusokat hoz létre.

**Vállalt működés**

- `LEHET-AC-01` „Általános” típus minden szinten
- `LEHET-AC-02` Saját rekordtípus (Pro)
- `LEHET-AC-03` Kötelező fél típusonként
- `LEHET-AC-04` Választólista-értékek típusonként
- `LEHET-AC-05` Útvonal
- `LEHET-AC-06` Kapcsolattartói szerep (Pro)
- `LEHET-AC-07` Teljesítendő (Pro)
- `LEHET-AC-08` A Szakaszok az Objektum-kezelőben
- `LEHET-AC-09` A lehetőség lapján a tevékenységek jobbra felül, szem előtt vannak

### Hozzájárulás és leiratkozás

Ez a terület azt tartja nyilván, ki mihez járult hozzá: a szervezet marketing-leveleihez, a platform tájékoztatásához, a telefonos megkereséshez és a sütikhez (a név nyilvános megjelenítéséhez adott korábbi hozzájárulások megmaradnak). Minden nyilatkozat egy **csak bővíthető naplóba** kerül: utólag nem javítható és nem törölhető, a visszavonás új sor. A naplósor azt is rögzíti, melyik szövegváltozat volt érvényben. A leiratkozás **szervezetenként** működik: aki egy szervezet levele alól leiratkozik, a többi szervezetnek adott hozzájárulását megtartja. A marketing-levél küldése előtt a rendszer mindig megnézi a legfrissebb nyilatkozatot.

**Mit nem rögzítünk:** IP-címet a hozzájárulásnál nem, mert a bizonyíték a szövegváltozat, az időbélyeg és a forrás; a süti-döntés a böngészőben él, a szerveren nem naplózódik (a sáv szövege verziózott). A támogató ÁSZF-elfogadása viszont naplósor (HOZZAJARULAS-AC-10). A régi hírlevél-feliratkozás (napló nélkül) kivezetve.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Adományozó / kontakt** | Adományozáskor vagy lead-űrlapon hozzájárul; a levél alján lévő linkkel leiratkozik; a sütisávon dönt. |
| **Szervezeti admin** | A kontakt adatlapján látja a „Kontakt-hozzájárulások” listát, és a „Hozzájárulás rögzítése” gombbal felveheti a telefonon, papíron vagy személyesen kapott nyilatkozatot. |
| **Futó, szervezeti felhasználó** | Az összesítő értesítő levelek alól külön leiratkozhat. |

**Vállalt működés**

- `HOZZAJARULAS-AC-01` A napló csak bővíthető
- `HOZZAJARULAS-AC-03` Két hozzájárulás-réteg él
- `HOZZAJARULAS-AC-04` Minden naplósor egy szervezethez tartozik
- `HOZZAJARULAS-AC-05` A leiratkozás szervezetenként szól
- `HOZZAJARULAS-AC-06` Marketing-levél csak hozzájárulással, mindig leiratkozó linkkel
- `HOZZAJARULAS-AC-07` Az adományozáskor adott hozzájárulás csak „felfelé” ír
- `HOZZAJARULAS-AC-08` Süti
- `HOZZAJARULAS-AC-10` A támogató ÁSZF-elfogadása naplósor
- `HOZZAJARULAS-AC-11` A platform nem kér marketing-hozzájárulást
- `HOZZAJARULAS-AC-12` Hírlevél a rendezvényen
- `HOZZAJARULAS-AC-13` Magyar, üzleti feliratok egy közös szótárból
- `HOZZAJARULAS-AC-14` A naplózott rendszerlevelekben a személyes megerősítő és lemondó linkek rejtve vannak
- `HOZZAJARULAS-AC-15` A köszönőlevélből is egy kattintással le lehet iratkozni
- `HOZZAJARULAS-AC-16` A leiratkozás válasza semleges
- `HOZZAJARULAS-AC-17` Nincs hozzájárulás a név nyilvános megjelenítéséhez

### Journey és levelezés

A Fundraiser One-szervezet két módon ír a támogatóinak: **kézzel**, egy kontakt lapjáról egyetlen levelet, és **automatikusan**, journey-vel. A journey levelek egyenes sora („1. levél, 3 nap múlva 2. levél…”), amelyet a rendszer magától küld, ha a kontakt belép: egy eseményre (új érdeklődő, állapotváltás), kézi indításra, vagy kampánynál a kezdő időpontban. Minden levél a szervezet **e-mail sablonjából** és **levélpapírjából** (fejléc, aláírás, jogi sáv) áll össze, és egy közös küldő magon megy ki, amely ellenőrzi a hozzájárulást, a letiltást, a napi keretet és a levél-módot (a Prod alatt az engedélyezett címeket). A Fussuk Össze-n journey nincs; ott a köszönőlevél és a platform levelei régi, rögzített sablonnal mennek.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Szervezeti admin (FR1)** | Sablont és levélpapírt készít, beállítja a küldő domaint, journey-t épít és aktivál, kontaktot léptet be, kontakt lapjáról levelet ír. Csak a saját szervezete adatait látja. |
| **Támogató (címzett)** | Leveleket kap; a marketing-levél alján „Leiratkozás” link van, amely csak az adott szervezettől iratkoztat le. |

**Vállalt működés**

- `JOURNEY-AC-01` Globális zár
- `JOURNEY-AC-02` Marketing-levél csak hozzájárulással
- `JOURNEY-AC-03` Letiltott (visszapattant) címre semmi nem megy
- `JOURNEY-AC-04` Kapcsolatban lévő kontakt
- `JOURNEY-AC-05` Napi keret
- `JOURNEY-AC-06` Kérés-fék, csak marketing-levélre
- `JOURNEY-AC-07` Egy lépés egyszer megy ki
- `JOURNEY-AC-08` Kilépés állapotváltásra
- `JOURNEY-AC-09` Automatikus UTM
- `JOURNEY-AC-10` Szervezetenkénti leiratkozás
- `JOURNEY-AC-11` Teszt mód — kivezetve
- `JOURNEY-AC-12` A Fussuk Össze-n nincs journey
- `JOURNEY-AC-13` Rendszerlevelek Fundraiser One-szervezetnél
- `JOURNEY-AC-14` Köszönőlevél adomány után
- `JOURNEY-AC-15` Levél-mód környezetenként
- `JOURNEY-AC-16` Naptári indítók
- `JOURNEY-AC-17` Az állapotváltásos indító a pár első megjelenésekor is beléptet
- `JOURNEY-AC-18` Kézi rögzítésből csak a Lakossági adomány léptet be, és csak a Welcome journey-be
- `JOURNEY-AC-20` Az útmutató (onboarding) levél biztonságos küldése
- `JOURNEY-AC-21` A support-értesítő és a többi, felhasználói szöveget idéző rendszerlevél
- `JOURNEY-AC-22` Válaszcím-ellenőrzés a journey-ben
- `JOURNEY-AC-23` Hibás letiltás-ellenőrzésnél a levél nem megy ki
- `JOURNEY-AC-24` Kivétel a letiltás alól: a belépési levél és a platform postafiókja
- `JOURNEY-AC-25` A közös platform-cím kerete
- `JOURNEY-AC-26` A napi keretet a platform admin szervezetenként felülírhatja
- `JOURNEY-AC-27` A részletes oldal lekérdezési hibánál hibaüzenetet mutat, nem a »nem található« szöveget
- `JOURNEY-AC-28` Az „Új támogatás” és az „Új rendszeres támogatás” indító beléptet
- `JOURNEY-AC-29` Szolgáltató-független réteg
- `JOURNEY-AC-30` Küldő fiók
- `JOURNEY-AC-31` Nincs csendes visszaesés
- `JOURNEY-AC-32` A rendszer- és a belépési levél a platform tenantjáról megy
- `JOURNEY-AC-33` Havi levélkeret csomagonként
- `JOURNEY-AC-34` Betelt keretnél
- `JOURNEY-AC-35` A tömeges küldés lapja kiküldés előtt jelzi
- `JOURNEY-AC-36` Küldési időablak
- `JOURNEY-AC-37` A küszöb módosítása nem léptet be senkit
- `JOURNEY-AC-38` Rendszeres elmaradás paraméterrel
- `JOURNEY-AC-39` Lejáró kártya paraméterrel
- `JOURNEY-AC-40` Évforduló paraméterrel
- `JOURNEY-AC-41` Új támogatás összeghatárral
- `JOURNEY-AC-42` Két aktív journey ugyanazzal az indítóval, eltérő paraméterrel
- `JOURNEY-AC-43` Két külön indító választható
- `JOURNEY-AC-44` Egy ügyre egy belépés
- `JOURNEY-AC-45` A journey-nek cél adható zárt készletből
- `JOURNEY-AC-46` Aki eléri a célt, kilép
- `JOURNEY-AC-47` Az eredményekben cél-konverzió
- `JOURNEY-AC-48` A lépésre egy feltétel tehető zárt készletből
- `JOURNEY-AC-49` Nem teljesülő feltételnél a lépés kimarad
- `JOURNEY-AC-50` Az aktiválás ellenőrzi a feltételt
- `JOURNEY-AC-51` A lépés típusa Levél vagy Feladat
- `JOURNEY-AC-52` A feladat a kontakthoz kötve jön létre
- `JOURNEY-AC-53` Egy lépés egy feladatot hoz létre
- `JOURNEY-AC-54` Hívás típusú feladat csak telefonos hozzájárulással
- `JOURNEY-AC-55` A feladat-lépés nem levél
- `JOURNEY-AC-56` Az eredményekben
- `JOURNEY-AC-57` Dátum-alapú általános indító
- `JOURNEY-AC-60` Minden levélút SES-en
- `JOURNEY-AC-61` Tenant szervezetenként
- `JOURNEY-AC-62` Visszapattanás és panasz a tiltólistára
- `JOURNEY-AC-63` Követés minden levélben
- `JOURNEY-AC-64` Kvóta-őr
- `JOURNEY-AC-65` Egyedi levél nem-marketing jelölővel
- `JOURNEY-AC-66` A tömeges levél automatikus féke
- `JOURNEY-AC-67` Aktív journey lépései
- `JOURNEY-AC-68` A tranzakciós levél nem vész el
- `JOURNEY-AC-69` Rendezvény-levelek
- `JOURNEY-AC-70` Rendezvény-indító
- `JOURNEY-AC-72` A Marketing kikapcsolásakor a journey-k szünetelnek
- `JOURNEY-AC-73` Melléklet a levélrétegben
- `JOURNEY-AC-74` Az E-mail beállítások oldal nem villog és nem jelez hamis hibát
- `JOURNEY-AC-75` Az Új levél ablakban a Küldés gomb alacsony ablakban is látszik
- `JOURNEY-AC-76` Egyedi mező a levélben
- `JOURNEY-AC-77` Forrás-szűrő a „Lead jött létre” indítón
- `JOURNEY-AC-78` A levél a szervezet adatait is meg tudja szólítani
- `JOURNEY-AC-79` A journey a Cég adatai szerint is elágazhat
- `JOURNEY-AC-80` Küldő domain csak igazolt szervezethez
- `JOURNEY-AC-81` Tranzakciós journey-levél csak kártya- vagy fizetés-indítónál
- `JOURNEY-AC-82` A levélben csak a sablon változói cserélődnek
- `JOURNEY-AC-83` A levélkeret címzettben számol
- `JOURNEY-AC-84` Lépés nélküli journey nem aktiválható
- `JOURNEY-AC-85` A levelek és a kattintások naplójában a személyes lemondó, kártyafrissítő és megerősítő linkek rejtve vannak
- `JOURNEY-AC-86` A próbalevél korlátos
- `JOURNEY-AC-87` Egy sablon nem lassíthatja le a közös küldőt

### Riportok

A Riportok a Salesforce Reports lebutított változata kis szervezeteknek. A szervezet egy zárt adatkörből (**report type**) indul: Kontaktok, Támogatások, Vállalások, Lehetőségek, Levelek (**), Tagságok (**, Pro) vagy Felosztások (**, Pro, bekapcsolt Felhasználási célokkal). Ebből maga állítja össze, mely oszlopokat lássa, mire szűrjön, mi szerint rendezzen, és hogyan csoportosítson. A riport elmenthető, és a szervezet minden felhasználója látja és szerkesztheti. Az eredmény XLSX-be exportálható; minden export naplózódik. Grafikon, dashboard és képlet nincs. A journey-k eredményét (a levelezés „tölcsérét”) nem itt, hanem a journey-lapon lehet látni.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Szervezeti admin** (Fundraiser One termékkel) | A saját szervezete riportjait látja, újat hoz létre, ment, töröl, exportál. Csak a saját szervezete adatát éri el. |
| **„Megtekintés másként” módban** | Mentés és törlés nem fut le; a riport megnyitható és szűrhető, de **exportálni nem lehet** (a napló nem íródik, fájl nem készül; ). |

**Vállalt működés**

- `RIPORT-AC-01` Hét használható report type
- `RIPORT-AC-02` Minden riport a szervezeten belül publikus
- `RIPORT-AC-03` Szervezeti határ
- `RIPORT-AC-04` Kontaktok: sor = kontakt a saját szervezetében
- `RIPORT-AC-05` Összegezni csak a sor saját számmezőjét lehet
- `RIPORT-AC-06` Korlátok
- `RIPORT-AC-07` Export: csak XLSX, csak a részletsorok
- `RIPORT-AC-08` A jutalék-mezők csak platform adminnak
- `RIPORT-AC-09` Standard riportot nem lehet törölni
- `RIPORT-AC-10` Levelek report type: sor = egy levél egy embernek
- `RIPORT-AC-11` Három standard riport minden Fundraiser One-szervezetnél
- `RIPORT-AC-12` Teljes eredmény, nem az első 1000
- `RIPORT-AC-13` Pro-tartalmú riport-típus csak Pro-n

### Data Import

A Data Import app a szervezet korábbi nyilvántartását (Excel- vagy CSV-táblát) hozza be a Fundraiser One-ba, **két lépésben**. Az első a **betöltés**: a fájl sorai változatlanul, „Import rekordként” bekerülnek egy várakozó területre, és ekkor még semmi nem változik a kontaktok között. A második a **feldolgozás**: egy próbafuttatás megmutatja, mi történne (hány kontakt jön létre, hány frissül, mi hibás), és csak megerősítés után íródik be ténylegesen. Négy fajta adat tölthető be: Lead, Kontakt, Támogatás, Rendszeres vállalás. Mind a négy fajta feldolgozható; a Támogatás és a Vállalás feldolgozása levelet nem küld és journey-t nem indít. A próbafuttatás és a feldolgozás **a háttérben, a szerveren fut**: az oldal bezárható, a haladás később is látszik.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Szervezeti admin** (Fundraiser One termékkel) | Mintát tölt le, fájlt tölt be a saját szervezetébe, feldolgoz, átnézi az Import rekordokat. Több szervezetnél a betöltő elején választ. |

**Vállalt működés**

- `IMPORT-AC-01` Kétlépcsős betöltés
- `IMPORT-AC-02` A nyers sor változtathatatlan
- `IMPORT-AC-03` Határ: 30 000 adatsor és 15 MB fájlonként
- `IMPORT-AC-04` Azonosítás: e-mail → külső azonosító → új kontakt
- `IMPORT-AC-05` E-mail nélkül nem jön létre új kontakt
- `IMPORT-AC-06` Frissítés jóváhagyás nélkül; az üres érték nem töröl
- `IMPORT-AC-07` Másodlagos külső azonosító
- `IMPORT-AC-08` Hozzájárulás: a nyilatkozat dátuma dönt
- `IMPORT-AC-09` Az importált kontakt eredete „Import”
- `IMPORT-AC-10` Kártyaadat nem tölthető be
- `IMPORT-AC-11` Minden Fundraiser One-szinten elérhető
- `IMPORT-AC-12` Betölteni és feldolgozni csak Fundraiser One termékkel rendelkező szervezet nevében lehet
- `IMPORT-AC-13` A kontakt keresése és létrehozása
- `IMPORT-AC-14` Banki profil
- `IMPORT-AC-15` Duplikátum
- `IMPORT-AC-16` Vállalás-kötés
- `IMPORT-AC-17` Minta-felismerés
- `IMPORT-AC-18` A vállalás
- `IMPORT-AC-19` A betöltött támogatás
- `IMPORT-AC-20` Lapozás
- `IMPORT-AC-21` Nem forintos és nem havi sor hibás
- `IMPORT-AC-22` Az Import rekord részletes oldala minden rekordnál megnyílik
- `IMPORT-AC-23` Lekérdezési hibánál hibaüzenet jelenik meg
- `IMPORT-AC-24` Azt dolgozzuk fel, amit a próbafuttatás mutatott
- `IMPORT-AC-25` Ötödik típus: Cég
- `IMPORT-AC-26` Párosítás: adószám → pontos név → új Cég
- `IMPORT-AC-27` Frissítés
- `IMPORT-AC-28` Próbafuttatás, batch, háttér-feladat
- `IMPORT-AC-29` Választólista-érték ellenőrzése
- `IMPORT-AC-30` A betöltött szervezetek nevükkel látszanak
- `IMPORT-AC-31` 59 vagy 30 000 sor mellett is egy képernyő a feldolgozás
- `IMPORT-AC-32` Rövid, áttekinthető leképezés
- `IMPORT-AC-33` Egyedi objektum betöltése
- `IMPORT-AC-34` Hivatkozás nem található

### Feri (FeR1)

Feri a szervezet AI-asszisztense a Fundraiser One-ban, külön licenccel (FeR1, `feri` termék), bármely FR1-szint mellé, a Start mellé is. Az első változatban egy beszélgetős felület: a szervezet fundraising-asszisztense, amely a szervezet munkájában segít, magáncélú kérésben (pl. házi feladat, recept) nem — ilyenkor udvariasan visszaterel. Szervezetenként marketing-szerepre is állítható. Feri csak piszkozatot ír: nem küld, nem publikál, adatot nem módosít (ezt a rendszer-utasítás mondja a modellnek; a modellnek nincs is eszköze ilyesmire). A szervezet adatait három szűk olvasó eszközön át látja, mindig a bejelentkezett felhasználó jogával (lásd „Amit Feri a szervezetről lát”); feladatot javasolhat, amelyet a felhasználó a Feladatok fülön kezel; a Social media képességével közösségimédia-poszt-piszkozatokat készít, amelyeket a felhasználó a Jóváhagyás fülön szerkeszt, képpel lát el és hagy jóvá. A Fundraiser One működéséről és a fundraising-módszertanról a saját tudásbázisából válaszol (lásd „FR1-tudásbázis és módszertan”), és az **FR1 Bevezetés** projektben a szervezet beállítását lépésenként végigvezeti (lásd ott; három területen (az alap arculat színei, a szervezet leírása, a gyári journey-k levelei és indítása) beállítási javaslatot tesz, amelyet a felhasználó jóváhagyása élesít és vissza lehet állítani). A szervezetről közös **Szervezeti memóriája** is van: amit a beszélgetésekből naponta megtanul, vagy amit kifejezetten feljegyeztetnek vele, azt minden beszélgetésben figyelembe veszi (lásd „Szervezeti memória”).

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Szervezeti admin** (a szervezetnek FeR1-licence van) | A Feri app Beszélgetés fülén beszélget; a saját beszélgetéseit látja, a szervezet havi keretét és felhasználását is. Más admin beszélgetését nem látja. Ő hozza létre és állítja be a projekteket (a szervezet minden adminja látja és szerkeszti őket), ő szerkeszti, választ képet és hagyja jóvá a posztokat a Jóváhagyás fülön. |

**Vállalt működés**

- `FERI-AC-01` A Feri külön licenc, bármely Fundraiser One-szint mellé kérhető
- `FERI-AC-02` Feri csak szerző: piszkozatot és javaslatot ír; küldés, publikálás és a szervezet adatának közvetlen módosítása nincs
- `FERI-AC-03` A modellhez személyes adat nem jut: küldés előtt helyőrző kerül a helyére; az Anthropic felé csak a maszkolt szöveg megy
- `FERI-AC-04` A havi keret forintban, szervezetenként adott; 0 vagy hiányzó beállítás = nincs keret = a cset nem indul
- `FERI-AC-05` A hatókör szűk és szakmai: Feri a szervezet munkájában segít, a magáncélú kérést elhárítja
- `FERI-AC-06` A keretet az elszámolt költség és a még nyitott foglalások terhelik; a hibás hívás nem terheli
- `FERI-AC-07` A beszélgetés személyes: a felhasználó csak a saját beszélgetéseit látja
- `FERI-AC-09` A poszt útja: piszkozat → jóváhagyott → ütemezett → megjelent; a piszkozat elvethető, a sikertelen ütemezés vagy közzététel hibás állapotot kap
- `FERI-AC-10` A posztot és a projekteket a szervezet adminja írja; a poszthoz a Feri-licenc mellett Fundraiser One is kell
- `FERI-AC-11` A projekt- és a szervezeti instrukció szövege a modell előtt maszkolódik; személyes adatot ide nem szabad írni (a felület is figyelmeztet)
- `FERI-AC-13` A jóváhagyás után a poszt kézi lépés nélkül a Bufferbe kerül, a tervezett időpontra; az ütemezett és a hibás állapotot a szerver írja, a felhasználó nem
- `FERI-AC-15` A Bevezetésben a „kész” állapotot a rendszer adata mondja ki, nem a felhasználó állítása és nem a modell
- `FERI-AC-16` Feri a rendszer működéséről a tudásbázisból válaszol, nem találgat; a tudásbázis ügyfélnek szűrt (belső szakaszok, platform-admin terület, döntés- és teendő-hivatkozások nélkül), és a telepítés a kiadott dokumentációból tölti be
- `FERI-AC-17` A Feri próbaidőszaka bejelentkezés nélkül, egy kattintással lemondható a próba-levelekben kapott egyszer használható linkről (a lemondáskor a Feri azonnal megszűnik, terhelés nincs; visszajelzés kérhető, nem kötelező)
- `FERI-AC-18` Egyedi támogatói adatot (név, elérhetőség, egyéni adomány) egyik eszköz sem ad; a nyitott lehetőségeket azonosítóval és összeggel listázhatja, név és szabad szöveg nélkül; a 3 alatti elemszámú havi csoport összege rejtve; a teszt-kontaktok kimaradnak
- `FERI-AC-19` A Szervezeti memóriába csak az kerülhet, amit a munkatárs mondott vagy elfogadott; a személyes adatot tartalmazó bejegyzés kimarad
- `FERI-AC-20` A szervezeti instrukciót a szervezet adminja írja (legfeljebb 12 000 karakter); Feri tényként kezeli, de számot és eredményt csak a rendszer adatából vagy a felhasználótól mond
- `FERI-AC-21` A szervezet maga is előfizethet; a hozzáférést az előfizetés állapota adja
- `FERI-AC-22` Fizetési hátralékban 7 napig még van hozzáférés
- `FERI-AC-23` Az előfizetés indulásakor legalább 15 000 Ft/hó Feri-keret
- `FERI-AC-24` A felhasználó csak piszkozat, jóváhagyott és elvetett között léptethet
- `FERI-AC-25` A jóváhagyó és az időpont a rendszerből rögzül
- `FERI-AC-26` Feri piszkozatának eredeti szövege megmarad
- `FERI-AC-31` A havi csoport budapesti idő szerint képződik
- `FERI-AC-32` Feri összesített eszközzel látja 12 hónapra havonta
- `FERI-AC-33` A számok egyeznek a Vállalások riport számaival
- `FERI-AC-35` Hétfőn (budapesti 8 óra) szervezetenként legfeljebb három teendő készül a szervezet adataiból
- `FERI-AC-36` Minden teendő mellett ott a szám és a szabály, amiből született
- `FERI-AC-37` A futás a szervezet Feri-keretéből megy
- `FERI-AC-38` Feri olvasó eszközzel látja az elmúlt 12 hónap hírleveleinek, journey-leveleinek és kampányainak eredményét
- `FERI-AC-39` Hírlevél, journey-levél és poszt írásakor Feri megnézi, mi működött korábban, és hivatkozik rá
- `FERI-AC-40` Feri jóváhagyott hírlevél- és journey-javaslatának kártyáján a kiküldés után megjelenik az eredmény
- `FERI-AC-41` Az eszköz számai egyeznek a Levelek riport számaival
- `FERI-AC-42` A napi tanulás a lezárult küldések összesített eredményéből tanulságot jegyezhet a Szervezeti memóriába
- `FERI-AC-43` A havi keret százalékban látszik, az újraindulás dátumával és időarányos színnel
- `FERI-AC-44` 80%-nál figyelmeztetés
- `FERI-AC-45` A hónapot a szerver adja budapesti idő szerint
- `FERI-AC-48` A beszélgetés gazdája átnevezheti a beszélgetést; a cím nem tartalmazhat személyes adatot
- `FERI-AC-49` Az első válasz után Feri rövid címet ad
- `FERI-AC-50` A szervezeti tény típussal, forrással és dátummal tárolódik; a szervezet adminja írja, szerkeszti, visszavonja
- `FERI-AC-51` Feri tényt csak javasol
- `FERI-AC-52` A jóváhagyott tény erősebb a memóriánál
- `FERI-AC-53` Feri megnevezi, melyik tényt használta
- `FERI-AC-54` Feri a célcsoportot szabályként javasolja, nevek nélkül; a létszámot a rendszer adja, 3 alatt rejtve
- `FERI-AC-55` A javaslat kártyán jelenik meg; jóváhagyáskor kontakt-nézet lesz belőle, amelyet journey és hírlevél is használhat
- `FERI-AC-56` A modellhez a szegmens tagjairól személyes adat nem jut
- `FERI-AC-57` A hírlevél-sorozat rögzített sablonját és címzett-nézetét Feri alapból használja
- `FERI-AC-58` A „Tedd feladatnak” és a „Csinálj belőle posztot” gomb Feri legutóbbi válaszából javaslatot készít
- `FERI-AC-59` Az első hónapod: öt mérföldkő a rendszer adataiból, Feri a következő lépést javasolja
- `FERI-AC-60` Feri új journey-t is javasolhat; vázlatként jön létre, elindítani te tudod
- `FERI-AC-61` A kuponos kedvezmény vége előtt egy emlékeztető levél megy a szervezet adminjainak
- `FERI-AC-62` Félbeszakadt kérés
- `FERI-AC-63` Buffer-küldés egyszer és újrapróbával
- `FERI-AC-64` Kézi licenc a Számlázáson
- `FERI-AC-65` A testreszabás belépője
- `FERI-AC-66` Az arculat leolvasása a weboldalról
- `FERI-AC-67` Három mintaoldal piszkozatként
- `FERI-AC-68` Feri a leveleidben használhatja az egyedi mezőidet, például a felmérés eredményét
- `FERI-AC-69` Feri a felmérésből személyre szabott elemzést készít
- `FERI-AC-70` Az elemzés igényes PDF-ben érkezik
- `FERI-AC-71` Kiküldés előtt Feri ellenőrzi az elemzést
- `FERI-AC-72` Az elemzés csak zöld ellenőrzéssel megy ki magától; alapból jóváhagyásra vár
- `FERI-AC-73` A kiküldés után követő feladat jön
- `FERI-AC-74` Naponta egy elemzés készül címenként és szervezetenként
- `FERI-AC-75` Feri a levelekben a szervezet adatait is használhatja
- `FERI-AC-76` Feri teljes journey-t tud előkészíteni, feltételekkel
- `FERI-AC-77` Személyre szabott 1%-anyag egy gombnyomással
- `FERI-AC-78` A partner ellenőrzi és jóváhagyja a jelentést
- `FERI-AC-79` Feri a partnernél csak a jelentést írja, a szervezet adataihoz nem fér
- `FERI-AC-80` Ha Feri hibázik, a hiba oka azonnal látszik
- `FERI-AC-81` Feri képességei minden kiadás előtt éles próbán mennek át
- `FERI-AC-82` Ferinek anyagot lehet adni; a csatolt képet látja, a rendszer személyes adatai továbbra is el vannak zárva előle
- `FERI-AC-83` A posztok a szervezet saját képeivel és videóival mennek ki
- `FERI-AC-84` A szervezet egyszer feltölti, Feri minden beszélgetésben használhatja
- `FERI-AC-85` Feri a szervezet saját anyagaiból idéz, megnevezve a forrást
- `FERI-AC-86` Feri a posztokat és hírleveleket a legerősebb modellel írja
- `FERI-AC-87` Feri a projektben megadott hosszon és hangon ír
- `FERI-AC-88` Feri válasza egy kattintással másolható
- `FERI-AC-89` A Jóváhagyás fülön csak a releváns felmérés-elemzések látszanak
- `FERI-AC-90` Külön Social media projekt vihető minden Facebook-oldalra és LinkedIn-profilra
- `FERI-AC-91` A poszt arra az oldalra megy, amelyet a projektben kiválasztottál
- `FERI-AC-92` Amit Feri tanul, azt te hagyod jóvá
- `FERI-AC-93` A hétfői levélből egy kattintással elfogadod vagy elveted, amit Feri tanult
- `FERI-AC-94` Feri csak azt jegyzi meg, amit kifejezetten szabálynak mondtál
- `FERI-AC-95` A Facebook-projektben tanult szabály a LinkedIn-posztba nem kerül át
- `FERI-AC-96` A videós poszthoz Feri briefet ír a videókészítőnek
- `FERI-AC-97` Feri hosszú válasza nem vész el: egy gombbal folytatja
- `FERI-AC-98` Feri lépésenként, olvasható részekben dolgozik
- `FERI-AC-99` Feri csetje nyugodtabb, dokumentumszerű felületet kapott
- `FERI-AC-100` A beragadt vagy fölösleges poszt egy kattintással törölhető, a Bufferből is
- `FERI-AC-101` Képernyőképet egy mozdulattal adhatsz Ferinek
- `FERI-AC-102` Feri ott folytatja, ahol abbahagytad
- `FERI-AC-103` Az oldalsávban mindig látszik, melyik projektben és beszélgetésben vagy
- `FERI-AC-104` Feri látja, mi ment ki és mi működött
- `FERI-AC-105` A Bufferben írt posztok is egy helyen látszanak
- `FERI-AC-106` Feri hozzád igazodik
- `FERI-AC-107` Minden poszthoz kapsz márkahű képet, fotó nélkül is, a csatorna saját arculatával
- `FERI-AC-109` Egy feltöltött dokumentum nem adhat utasítást Ferinek
- `FERI-AC-110` Jóváhagyás előtt látod, hová visz a levél minden linkje
- `FERI-AC-111` A jóváhagyott poszt módosítása új jóváhagyást kér
- `FERI-AC-112` Feri tudásbázisa csak az ügyfélnek szóló leírást tartalmazza
- `FERI-AC-113` Egy beküldés nem tartja fel a többit

### Arculat és sablonok

A szervezet **arculata** egy helyen él: logó, hivatalos weboldal, **Arculat-készlet** (öt szín, két betű, gombalak, nyitókép-elrendezés, fejléc-hivatkozások; ) és egy e-mail fejlécképe. Ebből kapja a kinézetét a három nyilvános oldal (adományoldal, lead-oldal, rendezvény-oldal) és a szervezeti levél. A beállítás nélküli szervezet oldala nem változik: minden új mező üresen a korábbi megjelenést jelenti. A Lead- és a Rendezvény-oldalnak saját nyitóképe és bevezetője is lehet; ahol nincs, az Adományoldalé érvényes. Az **adományoldal** mindig egy **sablonból** készül: a sablon a szervezeté, és megszabja, mit szerkeszthet a szervezet az oldalon (ezt a sablon „zárolja”). Az oldal kinézetét az **elrendezés** adja: **Sáv**, **Osztott** vagy **Borító**; ezt a szervezet oldalanként maga választja. A **lead-oldalnak** nincs sablonja, közvetlenül az arculatot és egy elrendezést használ. A **levél** külön úton megy: e-mail sablon és levélpapír (fejléc, aláírás), az arculat színeivel indítva.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Szervezeti admin** | Beállítások → Szervezet → **Arculat**: hivatalos weboldal, logó, öt szín, betűk, gombalak, nyitókép-elrendezés, fejléc-hivatkozások, a Lead- és Rendezvény-oldal nyitóképe és szövege, e-mail fejléckép; Fundraiser One-nál ugyanitt a levél fejlécei és aláírásai. Az adományoldalain elrendezést választ és kitölti, amit a sablon enged. |

**Vállalt működés**

- `ARCULAT-AC-01` Egy arculat, egy forrás
- `ARCULAT-AC-02` A sablon alapból nem ír felül
- `ARCULAT-AC-03` Három elrendezés, a szervezet választ
- `ARCULAT-AC-04` A sablont a szervezet nem cserélheti
- `ARCULAT-AC-05` A platform adminra a zárolás nem vonatkozik
- `ARCULAT-AC-06` A levélpapír hivatkozás, nem másolat
- `ARCULAT-AC-07` Átlátszó kép átlátszó marad
- `ARCULAT-AC-08` A banki utalás blokk
- `ARCULAT-AC-10` A levélpapír és a lead-oldal Fundraiser One-funkció
- `ARCULAT-AC-11` Az oldalak szövege és a levélpapír-részek HTML-je védett
- `ARCULAT-AC-12` Üres sablon-lista = Start-alap
- `ARCULAT-AC-13` Az Arculat fülekre bontva
- `ARCULAT-AC-14` Olvasható levél-fejléc
- `ARCULAT-AC-15` Link az aláírásban
- `ARCULAT-AC-16` Hivatalos weboldal
- `ARCULAT-AC-17` Öt szín, a mai kinézet megmarad
- `ARCULAT-AC-18` Két betű, zárt listából
- `ARCULAT-AC-19` Gombalak és nyitókép
- `ARCULAT-AC-20` Fejléc: egy logó, legfeljebb három menüpont
- `ARCULAT-AC-21` Lead és Rendezvény saját arculat-füllel
- `ARCULAT-AC-22` A kész oldalak az arculatot viszik
- `ARCULAT-AC-23` Nyitókép öröklése
- `ARCULAT-AC-24` Összeg-javaslatok öröklése
- `ARCULAT-AC-25` Fejléc és favicon
- `ARCULAT-AC-26` Saját, márkahű képsablonok a posztokhoz, csatornánként

## Szervezetek, felhasználók, üzemeltetés

### Szervezet: regisztráció és beállítások

A szervezet (alapítvány, egyesület) a platform ügyfele: hozzá tartoznak az adományok, a kontaktok, az adományoldalak és a felhasználók. Szervezet kétféleképpen jön létre: a **`fundraiserone.hu`-n önkiszolgálóan** (a szervezet maga regisztrál), vagy a **platform admin hozza létre** kézzel (ez a Fussuk Össze gyűjtőszervezeteinek útja). A szervezet adminja a **Beállítások → Szervezet** menüben kezeli az alapadatokat, a Stripe-fiókot és a többi szervezeti beállítást. Hogy a szervezet mely appokat látja, azt a **termék-birtoklás** dönti el (Fussuk Össze, Fundraiser One).

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Szervezeti admin** | Regisztrál a `fundraiserone.hu`-n, kitölti az Alapadatokat, beállítja a Stripe-fiókot, szerkeszti a profilt, munkatársat hív meg. Látja, hogy nyitva van-e a gyűjtés. A **munkatárs** (a szervezet másik szintű felhasználója) mindezt a Stripe-fiók, a jogi és számlázási adatok és a felhasználók kezelése nélkül látja és végzi. |

**Vállalt működés**

- `SZERVEZET-AC-01` Egy e-mail-cím egy fióktípus
- `SZERVEZET-AC-02` Szervezet csak szervezeti e-mail-címmel
- `SZERVEZET-AC-03` Függő szervezeti meghívó mellett nem lehet új szervezetet regisztrálni
- `SZERVEZET-AC-04` A létrehozás idempotens
- `SZERVEZET-AC-05` Az új szervezet nyilvános oldalai alapból kikapcsoltak, és nem jelenik meg a publikus listákon
- `SZERVEZET-AC-06` A gyűjtést csak a platform admin zárja és nyitja
- `SZERVEZET-AC-07` A termék-birtoklás dönti el, mely appok látszanak
- `SZERVEZET-AC-08` A szervezet felhasználója két szintű: Admin vagy Munkatárs
- `SZERVEZET-AC-10` Minden adat a szervezethez tartozik
- `SZERVEZET-AC-12` Platform-szervezet pontosan egy van
- `SZERVEZET-AC-15` Kép törlése csak a szervezet saját mappájából
- `SZERVEZET-AC-16` Szervezetenként legfeljebb egy elsődleges kapcsolattartó van
- `SZERVEZET-AC-17` Az elsődleges kapcsolattartó telefonja nem üríthető, a szintje nem fokozható le
- `SZERVEZET-AC-20` Előfizetést csak a szervezet admin szintű felhasználója indíthat, és csak elfogadott ÁSZF mellett
- `SZERVEZET-AC-21` Egy szervezetnek egy élő Feri-előfizetése lehet, és a 30 napos próba szervezetenként egyszer jár
- `SZERVEZET-AC-22` A szint, a Feri-hozzáférés és a jutalék a Stripe-eseményekből igazodik, az események sorrendjétől függetlenül
- `SZERVEZET-AC-23` Lefelé váltás és lemondás kézi, jelzéssel
- `SZERVEZET-AC-24` A licencszámla és a gyűjtőszámla AAM, ÁFA nélküli, „már kiegyenlített”
- `SZERVEZET-AC-25` A szervezet titkos adatait csak a saját szervezeti admin és a platform admin látja
- `SZERVEZET-AC-26` A szervezet Stripe-fiókja a szervezethez kötött
- `SZERVEZET-AC-27` Az ÁSZF elfogadása kapu
- `SZERVEZET-AC-29` Levélkeret-áttekintő az E-mail beállításokban
- `SZERVEZET-AC-30` „Journey-beállítások” oldal
- `SZERVEZET-AC-35` Pro-kapu
- `SZERVEZET-AC-36` Az előfizetés indítható
- `SZERVEZET-AC-37` Egy élő licenc szervezetenként
- `SZERVEZET-AC-38` Idegen környezet számlázási eseménye
- `SZERVEZET-AC-39` Érthető hiba
- `SZERVEZET-AC-40` Számlázó-bekötés (Pro)
- `SZERVEZET-AC-41` A számla nem vész el
- `SZERVEZET-AC-42` Jegyvásárlási feltételek
- `SZERVEZET-AC-43` Webcím-azonosító
- `SZERVEZET-AC-44` Jogi adatok
- `SZERVEZET-AC-45` Az app-váltóban elöl a Fundraising, Marketing és Feri áll
- `SZERVEZET-AC-46` Csoportos Beállítások-menü
- `SZERVEZET-AC-47` A régi címek átirányítanak
- `SZERVEZET-AC-48` Két külön kapcsoló
- `SZERVEZET-AC-49` Ha a levélküldési keret kimerül, a regisztráció érthetően megmondja, mi történt és mit tegyél
- `SZERVEZET-AC-50` A munkatárs előre látja, mely szervezeti adatokat csak az admin módosíthat
- `SZERVEZET-AC-51` A szervezet és a képviselő elérhetősége egyértelmű, saját mezőkben él
- `SZERVEZET-AC-52` A Beállítások minden oldala kihasználja a képernyőt
- `SZERVEZET-AC-53` A beállítások morzsamenüje mindenhol magyar feliratot mutat
- `SZERVEZET-AC-54` A nyilvános cím a szervezeté
- `SZERVEZET-AC-55` Ami a szervezeté, nála marad
- `SZERVEZET-AC-56` A szerver csak nyilvános címről és a saját mappából olvas képet
- `SZERVEZET-AC-57` Más szervezet címe nem foglalható el
- `SZERVEZET-AC-58` Egy adószám, egy szervezet

### Felhasználók, belépés és szerepkörök

A platformon egy fiók egy e-mail-cím. Belépni a márka saját címén lehet (`fussukossze.hu/login`, `fundraiserone.hu/login`; az `/auth` ugyanaz az oldal), jelszóval, a Fussuk Össze-n Google-fiókkal is. Hogy belépés után mit lát valaki, azt a **szerepköre** dönti el: a szerepkör nyitja meg az **appokat** (névvel ellátott fül-készletek, mint a Salesforce appjai), az aktív app pedig a **fülek** (tabok) sorát. Appot az avatar-menüben (App Launcher) lehet váltani. A szervezeti appokat ezen felül a szervezet **termék-birtoklása** is kapuzza.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Fundraiser (nagykövet), csapatkapitány** | Regisztrál a `fussukossze.hu`-n vagy meghívóval, belép, a Fundraiser Appot használja. |
| **Szervezeti felhasználó** (admin vagy munkatárs) | Az admin regisztrál a `fundraiserone.hu`-n, vagy a platform admin hívja meg; a munkatársat a szervezet adminja hívja meg. A szervezeti appokat használja. |
| **Demó-igénylő** | A fundraiserone.hu főoldalán kér demót; a rendszer a saját demó-szervezetéhez **Munkatárs** szintű felhasználót hoz létre neki (meghívó-levéllel), aki 14 napig léphet be. Felhasználót nem hívhat meg, és a szervezet admin-beállításait nem kezelheti. |

**Vállalt működés**

- `SZEREPKOR-AC-01` Egy e-mail-cím egy fióktípus
- `SZEREPKOR-AC-02` Belépés a márka saját címén
- `SZEREPKOR-AC-03` Szerepkört csak platform admin állíthat
- `SZEREPKOR-AC-04` Más felhasználó e-mail-címe és telefonja
- `SZEREPKOR-AC-05` Karbantartás
- `SZEREPKOR-AC-06` „Megtekintés másként” módban nincs export
- `SZEREPKOR-AC-07` A „Megtekintés másként” a felhasználó valódi adatkörét mutatja, csak olvasva, naplózva
- `SZEREPKOR-AC-10` A kijelentkezés hiba esetén is kiléptet
- `SZEREPKOR-AC-11` Az elfelejtett jelszó új jelszó megadására visz
- `SZEREPKOR-AC-12` Belépés után azonnal a saját appod és menüd jelenik meg
- `SZEREPKOR-AC-13` Másik felhasználóval belépve nem marad meg az előző menüje
- `SZEREPKOR-AC-14` Átmeneti hibánál érthető üzenet és automatikus újrapróba jön
- `SZEREPKOR-AC-15` A böngésző jelszókezelője megjegyzi és kitölti a belépést
- `SZEREPKOR-AC-16` A meghívó linkek biztonságosan tárolódnak és lejárnak
- `SZEREPKOR-AC-17` A szervezetként regisztráló nem kap futói szerepet
- `SZEREPKOR-AC-18` A kezdőlap soha nem üres
- `SZEREPKOR-AC-19` A Megtekintés módból kilépve rögtön a saját felületed jelenik meg
- `SZEREPKOR-AC-20` Megtekintés módban a mentés érthető üzenetet ad
- `SZEREPKOR-AC-21` A megtekintési sávban a szerepkör érthető neve áll
- `SZEREPKOR-AC-22` Az Alkalmazás-kezelőben bekapcsolod, amit használsz
- `SZEREPKOR-AC-23` Csak a bekapcsolt appok látszanak
- `SZEREPKOR-AC-24` Alapból minden app be van kapcsolva, amit használsz
- `SZEREPKOR-AC-25` Egy app kikapcsolása nem állítja le a nyilvános oldalaidat
- `SZEREPKOR-AC-26` Belépéskor ott folytatod, ahol legutóbb dolgoztál
- `SZEREPKOR-AC-27` Mindenhol a Fundraiser One márka látszik
- `SZEREPKOR-AC-28` A Rendezvénykezelés is kikapcsolható
- `SZEREPKOR-AC-29` A gyűjtési módok külön alkalmazások
- `SZEREPKOR-AC-30` Az Utcai gyűjtés appban a QR-kódok és az utcai oldalak
- `SZEREPKOR-AC-31` Partner szint: külső partner saját fiókkal, szűk jogokkal
- `SZEREPKOR-AC-32` A partner csak azt látja, amit kifejezetten neki nyitunk
- `SZEREPKOR-AC-33` Rekordonkénti láthatóság: szervezeti vagy privát
- `SZEREPKOR-AC-34` A partner leveleinek tartalma a partneré
- `SZEREPKOR-AC-35` A partner egyetlen, fókuszált appot kap
- `SZEREPKOR-AC-36` A meghívó-levelek korlátja
- `SZEREPKOR-AC-37` Más szerepköre nem kérdezhető le
- `SZEREPKOR-AC-38` Csak az nyilvános, akinek nyilvános oldala van
- `SZEREPKOR-AC-39` A szerepkörök kívülről nem kérdezhetők le
- `SZEREPKOR-AC-40` Külső kapcsolat, kulcs és keret csak az Adminé
- `SZEREPKOR-AC-41` Név és profilkép nem gyűjthető ki
- `SZEREPKOR-AC-42` A szervezet kapcsolói és szabályai csak az Adminé

### Adoption Dashboard

Az Adoption Dashboard a platform admin mérőfala: megmutatja, **hogyan használják a szervezetek a rendszert**, és **hol akadnak el az újak** a beállítás útján. A cél a : „minél okosabban mérjük a fontos dolgokat, és az alapján fejlesztünk tovább”. Új adatgyűjtés nincs: minden szám a rendszer meglévő adataiból jön, egy éjszakai **összesítő** (napi számítás szervezetenként) után. A dashboard csak ebből az összesítőből olvas, személyes adatot (név, e-mail, támogatói adat) nem mutat, csak szervezetet és számot.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| Szervezeti admin, futó | Nem látja: a fül nem jelenik meg, és a szerver (az adatbázis jogosultsága) sem adja ki az adatot. |

**Vállalt működés**

- `ADOPT-AC-01` Az Adoption fül a Platform Support első oldala, csak platform admin éri el
- `ADOPT-AC-02` A napi összesítő job szervezetenként és naponta számol
- `ADOPT-AC-03` Áttekintés
- `ADOPT-AC-04` Aktiválás
- `ADOPT-AC-05` A View As, a platform admin, a teszt- és demó-szervezetek alapból kiszűrve
- `ADOPT-AC-06` A dashboard csak az összesítésből olvas
- `ADOPT-AC-07` A súgó nem-találatai naplózódnak
- `ADOPT-AC-08` A Feri-lap mutatja

### Rövid linkek és megosztás

A rövid link egy könnyen megosztható cím (`r.fussukossze.hu/kovacs-anna`), ami a futó oldalára visz, és közben két dolgot csinál: megszámolja a megnyitásokat, és a cél-címbe kampány-jelölést (UTM-paramétereket) tesz, amiből később kiderül, melyik link hozta az adományt. Minden futó automatikusan kap három linket (személyes üzenet, közösségi poszt, e-mail), és tetszés szerint újakat is készíthet. Ha a linket Facebookon, Messengerben vagy WhatsAppban osztják meg, a megosztási előnézet (a kártya képpel és szöveggel) a futó saját adataival jelenik meg. A futó a **Támogatás Trackerben** látja, melyik linkje mennyi megnyitást és mennyi adományt hozott.

**Kik használják**

| Szereplő | Mit csinál itt |
|---|---|
| **Futó (nagykövet)** | A Fussuk Össze Futó app (korábban Fundraiser App, előtte Futó App) Home-ján és a Támogatás Trackerben látja a linkjeit; másol, megoszt, QR-kódot tölt le, új linket készít, átnevez (amíg senki nem nyitotta meg), archivál. |
| **Támogató** | Rákattint a linkre, és a futó oldalán köt ki. Semmit nem kell tennie; ha a süti-sávon elfogadja a sütiket, 30 napig „emlékszünk”, melyik linkről jött. |
| **Szervezeti admin** | Ma nem készíthet rövid linket. A támogatás és a rendszeres adomány lapján, valamint a riportban látja, melyik rövid linkről érkezett az adomány (csak a link nevét). A linkek közül a saját lead-oldalaiét látja. |

**Vállalt működés**

- `LINK-AC-01` A link neve (és a cél-címe) használat után nem változik
- `LINK-AC-02` Átnevezésnél
- `LINK-AC-03` A futó csak a saját linkjeit
- `LINK-AC-04` Az attribúció süti-hozzájárulás-kötött
- `LINK-AC-05` A Tracker azt mutatja, amit a futó ténylegesen gyűjtött
- `LINK-AC-06` Robot-megnyitás nem számít
- `LINK-AC-07` Nem éles környezetben
- `LINK-AC-08` Hiba esetén a link mindig visz valahova
- `LINK-AC-10` A fő alkalmazás `/r/<link-név>` útvonala csak a platform saját címeire irányít át
- `LINK-AC-12` A cél-cím csak `https://` lehet; a futó (és minden nem platform admin felhasználó) linkje csak a platform saját oldalaira
- `LINK-AC-13` Kattintást csak a szerver rögzít

### Ütemezett folyamatok

Néhány feladatot nem egy felhasználói kattintás indít, hanem az óra: az adatbázis időzítője (cron) meghatározott időben elindít egy szerverfüggvényt. Így mennek ki a **verseny-összesítő levelek** a futóknak és a szervezeteknek, így halad előre a **journey-motor**, így számolódnak újra éjszakánként a **kontaktok összesítő számai**. (A platform adminnak szóló napi duplikátum-lista megszűnt, .) Egy külön, igény szerint induló feldolgozó küldi ki a **belépési leveleket** a levélsorból. A jobok minden környezetben (Dev, Test, Demo, Prod) ugyanazok, a migrációból jönnek; a nem éles környezetben a levelek csak engedélyezett címekre mennek ki.

**Vállalt működés**

- `UTEMEZETT-AC-01` Dupla küldés nincs
- `UTEMEZETT-AC-02` Tiltólista
- `UTEMEZETT-AC-03` A futói leiratkozás típus szerinti
- `UTEMEZETT-AC-04` A verseny lezárása leállítja az összesítőket
- `UTEMEZETT-AC-05` A záró összesítő soha nem ütemezett
- `UTEMEZETT-AC-06` A journey-motor várakozik, nem dob el
- `UTEMEZETT-AC-07` A belépési levélsor
- `UTEMEZETT-AC-08` Karbantartás alatt
- `UTEMEZETT-AC-10` A futói záró összesítő tartalma
- `UTEMEZETT-AC-11` A háttér-munkasorok helyreállnak és ledolgozódnak

## Változásnapló

### r2026.12.30-2 — 2026-12-30

- **Ökoszisztéma:** Egy elrontott formázás nem akaszthatja meg az oldalt:
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** A jegyrendelés korlátai egységes választ adnak: · Az eseményenkénti 20 helyes korlát a meglévő helyeket számolja:

### r2026.12.30-1 — 2026-12-30

- **Ökoszisztéma:** nincs ügyfelet érintő változás.
- **Fussuk Össze:** Az alapító fotója középre került
- **Fundraiser One:** nincs ügyfelet érintő változás.

### r2026.12.29-4 — 2026-12-29

- **Ökoszisztéma:** nincs ügyfelet érintő változás.
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** A kifizetetlen jegyek hálózati korlátja a fizetős úton is él.

### r2026.12.29-3 — 2026-12-29

- **Ökoszisztéma:** A nyilvános címeket az adatbázis őrzi. · A rövid linkek és a profilképek nem listázhatók kívülről. · Egy adószám, egy szervezet. · A szerepkör elvétele a hozzáférést is elveszi. · Ügyfélkörnyezet létrehozásakor meglévő fiók nem lesz platform admin. · Újabb Excel-kezelő. · A formázott szövegek térközei szigorúbbak.
- **Fussuk Össze:** A csapat és a futó címe szabályos és egyedi. · A kikapcsolt vagy még nem aktivált csapat nem látszik. · A futó neve az azonosítójából nem kérdezhető le. · A kampányjelölés hossza korlátos.
- **Fundraiser One:** Az adományoldal címének szabályai szigorodtak. · A szervezet kapcsolói és szabályai csak az Adminé. · A jóváhagyott poszt módosítása új jóváhagyást kér. · A rendszeres támogatás lemondása azonnal teljes képet ad. · A rendezvény helyei korlátosak. · A rendezvény-levelek nem hordoznak idegen szöveget. · A levélküldés korlátai. · Feri linkszabálya szigorúbb. · Feri tudásbázisa csak az ügyfélnek szól. · Egy túl hosszú vagy hibás szöveg nem tartja fel Ferit. · Pontosabb Feri-elszámolás. · Jövőbeli dátumú hozzájárulás nem tölthető be. · A nyilvános demóban nem állítható be saját küldő domain. · Egy hibás támogatási jegy nem dönti meg a listát. · A lemondás módja a vállalás lapján is látszik.

### r2026.12.29-2 — 2026-12-29

- **Ökoszisztéma:** A kiadás karbantartás-lépései és a rövid link telepítője is a szűkített kulcsokkal és ellenőrzött kapcsolattal megy. · A tesztadat betöltése nem akad össze a percenként futó feladatokkal.
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** nincs ügyfelet érintő változás.

### r2026.12.29-1 — 2026-12-29

- **Ökoszisztéma:** A gyártósor bemenetei ellenőrzöttek. · A deploy-konzol csak azt adja ki, amit mutatott. · Szigorúbb szabályok az ügyfélkörnyezetek létrehozásánál és a kapu nélküli kiadásnál. · A kiadási folyamat kulcsai és adatbázis-kapcsolatai szűkebbek. · A kiadás kapui csak igazolt eredményt fogadnak el, a naplók pedig nem hamisíthatók. · A Dev és a Test heti újraépítése újra végigfut.
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** nincs ügyfelet érintő változás.

### r2026.12.28-5 — 2026-12-28

- **Ökoszisztéma:** nincs ügyfelet érintő változás.
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** nincs ügyfelet érintő változás.

### r2026.12.28-4 — 2026-12-28

- **Ökoszisztéma:** nincs ügyfelet érintő változás.
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** A CiviCRM ára a hazai bevezetés szerint szerepel. · A közösségi gyűjtés is szerepel a kiváltás-táblázatban.

### r2026.12.28-3 — 2026-12-28

- **Ökoszisztéma:** nincs ügyfelet érintő változás.
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** nincs ügyfelet érintő változás.

### r2026.12.28-2 — 2026-12-28

- **Ökoszisztéma:** nincs ügyfelet érintő változás.
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** Az árlistában az ellenőrzés dátuma egy sorban marad.

### r2026.12.28-1 — 2026-12-28

- **Ökoszisztéma:** nincs ügyfelet érintő változás.
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** A főoldalon látszik, mit válthat ki a rendszer. · Ábra a nyolc területről: · Külön blokk a marketing-automatizációról · Új főcím:

### r2026.12.27-8 — 2026-12-27

- **Ökoszisztéma:** Az ügyfélkörnyezet kiadás utáni ellenőrzése nem ad téves figyelmeztetést a Feri képkereső kulcsára
- **Fussuk Össze:** nincs ügyfelet érintő változás.
- **Fundraiser One:** Feri új alapmodellen dolgozik · Feri napi tanulásából nem vész el a több forrásból levont tanulság.
