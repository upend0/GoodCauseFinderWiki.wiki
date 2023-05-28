## Testresultat – testfall 3 & 4 & 5 – utfört 20230528 under iteration 7
-	Användaren ska kunna filtrera projekt efter kategori. Issue #3.
-	Användaren ska kunna filtrera efter en kategori i taget. Issue #4.
-	Det ska finnas minst 3 kategorier att filtrera efter. Issue #5.

**Testfallet genomfördes enligt följande:**
1.	Applikationen startades och navigeringen skedde till sidan där projekten visas.
2.	Det konstaterades att det fanns minst tre olika kategorier att filtrera projekten efter – Hälsa, Jämställdhet och Utbildning.
3.	Kategorin ”Jämställdhet” valdes att filtrera efter genom att klicka på motsvarande knapp.
4.	Det verifierades att endast projekten som ungefär bör tillhöra kategorin ”Jämställdhet” visades på sidan.
5.	Ovanstående steg upprepades för att testa filtrering efter varje kategori och det konstaterades att relevanta projekt visades korrekt.
6.	Filtrering efter flera kategorier samtidigt testades genom att klicka på olika knappar för kategorierna i följd. Det bekräftades att endast en knapp åt gången markerades med en blå-grön färg och att filtreringen fungerade korrekt.
7.	Det testades att filtrera efter en kategori i taget och det verifierades att filtret återställdes när en ny kategori valdes.

**Testresultat:**
Alla steg i testfallet var framgångsrika och uppfyllde de specificerade kraven. Applikationen möjliggjorde filtrering av projekt efter kategori, där endast projekten som ungefär borde tillhöra den valda kategorin visades på sidan. Projekten som inte tillhörde den valda kategorin var dolda eller borttagna från visningen. Filtrering efter flera kategorier gick inte att få, och det markerades endast en knapp åt gången och filtret återställdes korrekt när en ny kategori valdes. Detta bekräftar att funktionaliteten för filtrering av projekt efter kategori är implementerad och fungerar som förväntat.

![Test 3 & 4 & 5](/Testning/bilder/test3.png)

## Testresultat – testfall 6 & 7 & 8 – utfört 20230528 under iteration 7
-	Applikationen ska presentera sökresultat som matchar filtreringen i form av en lista med brickor. Issue #6.
-	Användaren ska kunna scrolla igenom en översikt av resultaten. Issue #7.
-	I resultatet ska varje projekt representeras av en bricka. Issue #8.

**Testfallet genomfördes enligt följande:**
1.	Applikationen startades och navigeringen skedde till sidan där projekten visas.
2.	Kategorin ”Jämställdhet” valdes genom att klicka på motsvarande knapp för filtrering.
3.	Det verifierades att resultatet presenterades som en lista med brickor.
4.	Varje projekt representerades korrekt av en bricka i filtreringsresultatet.
5.	Rullning genom översikten av resultaten testades genom att scrolla nedåt.
6.	Det konstaterades att flera brickor visades på skärmen samtidigt och att användaren kunde se en översikt över resultaten.
7.	Ovanstående steg upprepades för att testa olika filtreringar och det verifierades att resultaten presenterades som en lista med brickor, att användaren kunde scrolla igenom resultaten och att varje projekt representerades av en bricka.

**Testresultat:** 
Alla steg i testfallet var framgångsrika och uppfyllde de specificerade kraven. Applikationen presenterade filtreringsresultaten som en lista med brickor, där varje projekt representerades korrekt av en bricka. Användaren kunde scrolla igenom en översikt av resultaten och flera brickor visades samtidigt på skärmen. Detta bekräftar att funktionaliteten för filtrering och presentation av sökresultatet som en lista med brickor är implementerad och fungerar som förväntat.
