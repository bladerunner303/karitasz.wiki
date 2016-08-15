A rendszerben a ritkábban használt funkciókat nem felületről, hanem sh/bat scriptekkel lehet elvégezni. Ezek a következők

* install.sh

Lefuttatja az adatbázist létrehozó dml, ddl scripteket

Paraméterei sorrendben: 
- Adatbázis felhasználó
- Adatbázis jelszó
- Szerver ip
- Schema

`./Install.sh root root localhost karitasz`

* addUser.sh

Felhasználót hoz létre

Paraméterei sorrendben: 
- Adatbázis felhasználó
- Adatbázis jelszó
- Szerver ip
- Schema
- felhasználó név
- felhasználó e-mail
- jelszó hash

Jelszó hash előállításához online SHA256 generátorokat javasoljuk. ([jelsző]#[kulcs] mintának megfelelően kell össze állítani a sózott string-et. Tehát jelszó és a kulcs között egy # karakter található) 

`./addUser.sh root root localhost karitasz almafa kortefa@cseresznyefa.hu jelszohash`

* removeUser.sh

Felhasználót töröl

Paraméterei sorrendben: 
- Adatbázis felhasználó
- Adatbázis jelszó
- Szerver ip
- Schema
- felhasználó név

`./removeUser.sh root root localhost karitasz almafa`

