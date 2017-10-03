A felület a rendszerbe rögzített ügyfelek kezelésére szolgál. 

Keresni a refresh ikon segítségével lehet. Ekkor a rendszer a kereső mezőknek megfelelő találati listát ad vissza. A lista rendezhető a fejlécre kattintva. 
A rendszer - teljesítmény optimalizálás okokból - csak a találatok száma mezőben megadott számnak megfelelő találatot ad vissza, a rendezést is csak ezen állományon hajtja végre. 

A találati listában található ikonra kattintva lehet részleteket megnyitni. Ekkor módosítani is lehet az ügyfél adatait, illetve családtagjainak adatait a családtag fülön. 

A módosítások a mentés gombra kattintva kerülnek érvényesítésre, ha: 
- A kötelező mezők megadásra kerültek. 
- A telefonszámok, ha megadásra kerültek elfogadott formátumban van. A formátum változhat országonként ezért az engedélyezett formátumokat a rendszer regexp szabályként paramtéerként fogadja ( web.xml állományban a VALID_PHONE_NUMBER_REGEXP és VALID_PHONE_NUMBER_REGEXP_JS értékben. Előbbi a szerver oldali PHP ellenőrzést, utóbbi a kliens oldali js ellenőrzést tartalmazza)

A sikeres mentésről egy felvillanó, majd eltűnő ablak tájékoztatja a felhasználókat. A felületet ezt követően is be kell zárni cancel iconnal. 

Természetesen újonnan is rögzítésre kerülhet ügyfél. Ennek indítása az refresh ikon mellett található plussz ikonnal történik. 
A mentés gombra ekkor is lefutnak az ellenőrzések, de ekkor a rendszer megvizsgálja azt is, hogy az adott felhasználót rögzítették-e már korábban. Ezt a vizsgálatot csak új ügyfél rögzíténél végzi el, módosításnál nem. Ennek használatára találatokat keres: 
- Adószám, 
- tajszám, 
- telefonszám, 
- cím, 
- név 
egyezésre.

Ott ahol szóba jöhető ügyfelet talál ott azokat egy felugró ablakban megjeleníti. Ekkor a felhasználónak lehetősége van választani a potenciális ügyfelek közül a táblázat utolsó oszlopában található zöld pipa ikonnal. Így a kiválasztott ügyfél kerül betöltésre. 
A felhasználó mondhatja azt is, hogy egyik felajánlott ügyféllel nem egyezik a most rögzített.  Ekkor a folytatom a mentést funkció gombbal van lehetőség lecsukni az ablakot és befejezni az adatok perzisztálását. 

A részletek felületen a fentieken túl meglehet tekinteni: 
- Az ügyfélhez tartozó kérvényeket/felajánlásokat
- Az ügyfél adatváltozásai

További az ügyfélhez kapcsolódó funkció, hogy a rendszer az alapadatok fülön alul megjeleníti figyelmeztető szöveggel, ha az adott ügyfélnek van egy  a configban meghatározott hónapszámon belül szállított kérvénye/felajánlása. 
A hónap szám meghatározása a MAX_REPEAT_MONTHS rendszerparaméterrel kerül beállításra a web.xml állományban. 