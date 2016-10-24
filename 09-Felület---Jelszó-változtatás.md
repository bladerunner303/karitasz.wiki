A jelszó változtatás menüben lehetséges a bejelentkezett felhasználónak saját jelszavát megváltoztatni. A megváltoztatáshoz meg kell adni a régi, adott pillanatban érvényes jelszavát, és az új jelszót kétszer. Az új jelszóval a következő elvároskat támaszthatja a rendszer: 
- Ne szerepeljen egy előre megadott listán (web.xml FORBIDDEN_PASSWORDS paraméterben felsorolt jelszavak). Így van lehetőség a leggyakrabban használt és így a rossz indulatú támadok által elsőre leprobált jelszavak tiltására. (pl. password, 1234 stb...)
- Elérjen egy minimális hosszt. (web.xml MIN_PASSWORD_LENGTH paraméterben megadott szám a jelszó elvárt minimális hossza)

A jelszó változtatás a funkció gomb használatával lehetséges a szervernek elküldeni és siker esetén azonnal életbe lép. 

