# Testrapport iteration 5

## Testresultat – test 9 – utfört 20230512 under iteration 5
Projekts bricka innehåller bild, överskrift/projektnamn och namn på organisationen som driver projektet. Issue #9.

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

## Testresultat – test 10 – utfört 20230512 under iteration 5
Användare kan klicka på en bricka med ett projekt och komma till en sida med mer information om projektet. Issue #10.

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

