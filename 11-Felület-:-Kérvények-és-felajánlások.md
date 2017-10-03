A felület a rendszerbe rögzített kérvények/felajánlások kezelésére szolgál. (A kérvények és a felajánlások menü számos funkcióban hasonló, így egy fejezetben tárgyaljuk ezeket.)

Keresni a refresh ikon segítségével lehet. Ekkor a rendszer a kereső mezőknek megfelelő találati listát ad vissza. A lista rendezhető a fejlécre kattintva. A rendszer - teljesítmény optimalizálás okokból - csak a találatok száma mezőben megadott számnak megfelelő találatot ad vissza, a rendezést is csak ezen állományon hajtja végre.

A találati listában a következő ikonok találhatóak meg a tételek mellett: 
* Részletek
* Szállításra vár
* Visszahívásra vár
Utóbbi kettő ikon akkor jelenik meg - mintegy kiemelve az adott sort - amikor az adott kérvény/felajánlás adataiban a szállítást, visszahívást bejelölte a felhasználó. Az egér kurzort az adott ikon fölé húzva : 
* Szállítás esetén a szállítási cím. 
* Visszahívás vár esetén a telefonszám 
jelenik meg. 

Részletek ikonra kattintva lehet részleteket megnyitni. Ekkor módosítani is lehet az kérvény/felajánlás  adatait.
Új kérvény/felajánlás rögzítésére a refresh ikon melletti plusz jelet formáló ikont használva van lehetőség. 

A felületen ügyfél kiválasztást az ügyfél felirat melletti ikon segítségével lehet. Ekkor az "ügyfelek" menüpont jelenik meg felugró ablakban. Itt lehet keresni az ügyfelek között és a találati lista végén található zöld pipa ikon segítségével a kérvény/felajánláshoz rendelni az ügyfelet. 

Ha új ügyfél tartozik a kérvényhez/felajánláshoz az "ügyfelek" menüponthoz hasonlóan kell felvenni az ügyfelet, majd kikeresni és a kérvény/felajánláshoz rendelni. 

Egy kérvény/felajánlás rekordhoz több elem is tartozhat, amit az oldal alján a mentés ikon mellett található hozzáadás funkció (plusz jelet formáló ikon) segítségével lehet felvenni. 

Az elem felajánlás esetén tartalmazhat több kép fájlt is (gif vagy jpg formátumban). Ekkor a tallózás gomb segítégével lehet kiválasztani a fájlt, és a feltöltés gomb segítségével pedig feltölteni. 

A Típus lenyíló mezővel kilehet választani a kérvény/felajánlás elem típusát. Ha olyan típusra lenne szükségünk amely még nincs felvéve a hozzáadás funkció (itt plusz jelet formáló ikon) lehet hozzáadni. Elégséges üzleti megnevezést megadni, a rendszer ebből legenerálja a szükséges fizikai azonosított is. (ékezetes karakterek, szóközök cseréjével, nagybetűsítve GT_ prefixxel szúrja be az adatbázisba goods_type code típusként) 

A megadott típus azonosító 2 és 18 karakter közötti hosszúságú lehet (code állományba kerül és az ottani hosszúság állítja a korlátot. ) 

Típus direkt módosítására, törlésére jelenleg nincs lehetőség, viszont a rendszer új típus rögzítésekor törli azokat amelyek semmilyen kérvény/felajánlás elemhez nincsenek hozzárendelve. Tehát ha a felhasználó elírja a típust akkor azt úgy tudja javítani, hogy nem rendeli hozzá a kérvényhez/felajánláshoz, hanem a javított formában rögzíti a típust. A rendszer akkor a hibásan rögzített típust automatikusan törli. 

Mikor kiválasztottuk a típust a rendszer ellenőrzi, hogy milyen kérvény/felajánlás esetében várnak ugyanilyen típusú elemet. (Kérvény esetén a felajánlásokat, felajánlás esetén a kérvények között keres) 
A megjelenő találati listában kiválasztás funkcióval (zöld pipa ikon) lehet az adott elemhez rendelni a kérvényt felajánlást. 

A rendszer jelenleg ki szűri azokat is amiket az adott kérvény/felajánlás esetében már hozzárendeltek, de még nem mentettek el, illetve nem enged többet felvenni mint amennyi elemet felvettek a mennyiség mezőben. 

A rendszer csak az első 10 felajánlást dobja fel. A sorrend a kérvény/felajánlásban szereplő ügyfél minősítése, illetve a létrehozás ideje alapján történik. (Tehát előre kerülnek a kiemelt minősítésű ügyfelek és a régebbi tételek)

Az elem mentése után az a kérvény/felajánlás rekordhoz kerül. A felületen alúl táblázatos formában lehet megtekinteni. 
Ebben a táblázatban van lehetőség: 
* Az elmentett képek megtekintésére
* Az adott elem törlésére (mentés után nem visszavonható, fizikai törlés!) 
* Az adott elem szállítás kész státuszra állítására. ((mentés után nem visszavonható)
* A lehetséges kérvények/felajálás elemek lekérdezése, elemhez rendelése itt is lehetséges

Az idág rögzített változások csak az egész kérvény/felajánlás mentése után kerülnek eltárolásra. Ez a funkció az odlal alján jelenik meg. (merevlemezre mutató zöld nyíl ikon) 

Mentéskor a rendszer ellenőrzi: 
* felajánló, csak felajánlást. Kérvényező csak kérvényt adhat be. 
* Van-e az ügyfélnek másik folyamatban lévő (nem befejezett státuszú) igénye (ha van akkor nem adhat be újat) 
* Az ügyfél nem-e Tiltott státuszú (ekkor nem adhat be új kérvényt/felajánlást) 
* Van-e az ügyfélnek configban megadott hónap számon belül szállított kérvénye. (ha van akkor figyelmeztett a rendszer, de a felhasználó ezt felülírva elvégezheti a mentést) A hónap szám meghatározása a MAX_REPEAT_MONTHS rendszerparaméterrel kerül beállításra a web.xml állományban. 

A kérvény/felajánlás módosítás felületen a szállítások fülön a rendszer megjeleníti (és semmilyen más funkcióval nem szolgál) az adott kérvény/felajánlás rekordhoz tartozó összes szállítást. 


