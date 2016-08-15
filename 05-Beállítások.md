A rendszer beállításait egy xml alapú fájl szerkesztésével lehet módosítani. A módosítás azonnal érvényre lép, nem szükséges a szerver újraindítása. 


A beállító állomány helye: Config\web.xml

## Adatbázis kapcsolat
Beállítása _**configuration/database**_ útvonalon a következő szerint

Mező | Leírása
------------ | ------------  
type |Adatbázis típusa. Jelenleg csak MYSQL érték támogatott. 
serverAddress|Az adatbázis szerver ip címe (esetleg „localhost” string, ha az Apache szerveren fut az adatbázis is) 
port|Az adatbázis szerveren nyitott port (MySQL default 3306)
user|Adatbázis felhasználó névr
password|Adatbázis felhasználóhoz tartozó jelszó
schema|Adatbázis scéma megnevezés
