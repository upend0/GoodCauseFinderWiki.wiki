## Testresultat – testfall 12 – utfört 20230531 under iteration 8
Issue #12: Från info-sidan om ett projekt ska användaren kunna backa för att komma tillbaka till filtreringsresultatet.

**Testfallet genomfördes enligt följande:**
1.	Applikationen startades och navigeringen skedde till sidan "Projekt".
2.	En kategori valdes genom att klicka på motsvarande knapp för filtrering, t.ex. "Hälsa".
3.	Ett projekt valdes från filtreringsresultatet för att öppna info-sidan om projektet.
4.	Det verifierades att info-sidan om projektet visades korrekt.
5.	Det konstaterades att det fanns en möjlighet för användaren att backa eller gå tillbaka till filtreringsresultatet.
6.	Backa-knappen eller webbläsarens backa-funktion användes för att navigera tillbaka.
7.	Det noterades att användaren inte framgångsrikt återvände till filtreringsresultatet där de tidigare projekten visas. Istället kom användaren till sidan där alla projekt visas.

**Testresultat:** 
Steg 7 i testfallet misslyckades. Vid användning av backa-knappen eller webbläsarens backa-funktion kom inte användaren tillbaka till filtreringsresultatet. Istället kom de till sidan där alla projekt visas. Detta indikerar att funktionaliteten för att navigera tillbaka till filtreringsresultatet från info-sidan om ett projekt inte fungerar som förväntat.

## Slutgiltig testning

I slutet av projektet kördes alla test återigen. Än en gång gick alla test igenom förutom testfall #12.
