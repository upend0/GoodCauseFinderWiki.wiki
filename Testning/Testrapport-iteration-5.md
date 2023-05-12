# Testrapport iteration 5

## Testfall 9
Projekts bricka innehåller bild, överskrift/projektnamn och namn på organisationen som driver projektet. Issue #9.

### Teststeg:
1.	Starta applikationen och navigera till projektsidan där projektbrickorna visas.
2.	Identifiera en bricka som representerar ett projekt.
3.	Kontrollera att brickan innehåller en bild som korrekt representerar projektet. (Output: Korrekt bild visas på brickan)
4.	Kontrollera att brickan innehåller en överskrift eller projektnamn som tydligt identifierar projektet. (Output: Korrekt överskrift/projektnamn visas på brickan)
5.	Kontrollera att brickan innehåller namnet på organisationen som driver projektet. (Output: Korrekt namn på organisationen visas på brickan)
6.	Upprepa steg 2-5 för att testa flera olika projektbrickor och verifiera att alla brickor uppfyller kravet.

### Förväntat resultat:
-	Projekts bricka bör innehålla en bild som representerar projektet korrekt.
-	Projekts bricka bör ha en tydlig överskrift eller projektnamn som identifierar projektet.
-	Projekts bricka bör innehålla namnet på organisationen som driver projektet.

### Testresultat – test 9 – utfört 20230512 under iteration 5
Projekts bricka innehåller bild, överskrift/projektnamn och namn på organisationen som driver projektet

**Testfall genomfördes enligt följande:** 
1.	Startade applikationen och navigerade till projektsidan där projektbrickorna visas.
2.	Identifierade en bricka som representerade ett projekt.
3.	Konstaterade att brickan innehöll en och samma exempelbild för alla projekt. Bilden var inte specifikt anpassad för det aktuella projektet.
4.	Bekräftade att brickan innehöll en tydlig överskrift/projektnamn som korrekt identifierade projektet. Texten var genererad exempeltext som skilde sig åt för varje projekt.
5.	Verifierade att brickan innehöll namnet på organisationen som driver projektet. Namnet var också genererad exempeltext som var olika för varje projekt.
6.	Därtill fanns även en kort beskrivande text om varje projekt på varje bricka, vilket endast var ett frivilligt krav, även denna text genererad exempeltext som var olika för varje projekt.
7.	Upprepat steg 2-5 för att testa flera olika projektbrickor och konstaterade att samtliga brickor följde samma mönster: samma exempelbild användes för alla projekt, medan överskrift/projektnamn och namn på organisationen var genererad exempeltext som var unik för varje projekt.

**Testresultat:**
Testfallen var framgångsrika och kravet för att projekts bricka ska innehålla en bild, överskrift/projektnamn och namn på organisationen som driver projektet uppfylldes. Dock användes en och samma exempelbild för alla projekt, medan informationen om projekten var genererad exempeltext som skilde sig åt för varje projekt.

![Test 9](/Testning/bilder/test9.png)


## Testfall 10
Användare kan klicka på en bricka med ett projekt och komma till en sida med mer information om projektet. Issue #10

### Teststeg:
1.	Starta applikationen och navigera till projektsidan där projektbrickorna visas. (Indata: Inget specifikt)
2.	Identifiera en bricka som representerar ett projekt. (Indata: Projektbricka)
3.	Klicka på brickan för att öppna detaljsidan för projektet. (Indata: Klickhändelse på projektbrickan)
4.	Kontrollera att webbläsaren har navigerat till en ny sida som visar mer information om projektet. (Output: Navigerad till projektdetaljsidan)
5.	Verifiera att den nya sidan innehåller korrekt information om projektet, till exempel projektets namn, beskrivning, datum eller annan relevant information. (Output: Korrekt projektdetaljinformation visas)
6.	Kontrollera att den nya sidan har en tydlig navigationsmekanism för att återvända till projektsidan. (Output: Navigationsmekanism för att återvända till huvudsidan finns)
7.	Klicka på navigationsmekanismen för att återvända till projektsidan. (Indata: Klickhändelse på navigationsmekanism)
8.	Kontrollera att webbläsaren navigerar tillbaka till projektsidan och att projektbrickorna visas igen. (Output: Återvänder till projektsidan med synliga projektbrickor)
9.	Upprepa steg 2-8 för att testa att användare kan klicka på flera olika brickor och komma till rätt sidor med projektinformation. (Indata: Projektbrickor, klickhändelser och navigationsmekanismer)

### Förväntat resultat:
-	När användaren klickar på en bricka med ett projekt bör en ny sida öppnas som visar mer information om projektet. (Output: Navigerad till projektdetaljsidan)
-	Den nya sidan ska innehålla korrekt information om projektet. (Output: Korrekt projektdetaljinformation visas)
-	Det bör finnas en tydlig navigationsmekanism för att återvända till projektsidan. (Output: Navigationsmekanism för att återvända till projektsidan finns)
-	När användaren återvänder till projektsidan bör projektbrickorna visas igen. (Output: Återvänder till projektsidan med synliga projektbrickor)

### Testresultat – test 10 – utfört 20230512 under iteration 5
Användare kan klicka på en bricka med ett projekt och komma till en sida med mer information om projektet

**Testfallet genomfördes enligt följande:**
1.	Applikationen startades och navigeringen skedde till projektsidan där projektbrickorna visas.
2.	En bricka som representerade ett projekt identifierades.
3.	Brickan klickades på för att öppna detaljsidan för projektet.
4.	Det konstaterades att webbläsaren navigerade till en ny sida som visade mer information om projektet.
5.	Verifieringen utfördes och det bekräftades att den nya sidan innehöll korrekt information om projektet. Informationen genererades som exempeltext och var unik för varje projekt.
6.	Det bekräftades att den nya sidan hade en tydlig navigationsmekanism som möjliggjorde återgång till projektsidan.
7.	Navigationsmekanismen för att återvända till projektsidan klickades på.
8.	Det bekräftades att webbläsaren navigerade tillbaka till projektsidan och att projektbrickorna visades igen.
9.	Ovanstående steg upprepades för att testa flera olika brickor och verifiera att användaren kunde komma till rätt sidor med projektinformation.

**Testresultat:**
Samtliga steg i testfallet var framgångsrika och uppfyllde kravet enligt issue #10. När användaren klickade på en bricka med ett projekt öppnades en ny sida med mer information om projektet. Den nya sidan innehöll korrekt information, såsom projektnamn och detaljer, genererad som exempeltext som skilde sig åt för varje projekt. En tydlig navigationsmekanism fanns för att återvända till projektsidan, och när användaren återvände visades projektbrickorna igen.
Detta bekräftar att funktionaliteten för att klicka på en bricka med ett projekt och komma till en sida med mer information om projektet är implementerad och fungerar som förväntat.

![Test 10](/Testning/bilder/test10-1.png)

![Test 10](/Testning/bilder/test10-2.png)

