## Testfall 2 
Det ska finnas projekt från minst tre biståndsorganisationer. Issue #2.
### Teststeg:
1.	Starta applikationen och navigera till sidan där projekten visas.
2.	Kontrollera att det finns minst tre olika biståndsorganisationer representerade bland projekten. Namnet på organisationen ska stå på varje projekts bricka.
3.	Kontrollera att varje biståndsorganisation har åtminstone ett projekt presenterat.
### Förväntat resultat:
-	Antalet biståndsorganisationer representerade bland projekten bör vara minst tre.
-	Varje biståndsorganisation bör ha åtminstone ett projekt presenterat.

## Testfall 3 & 4 & 5  
-	Användaren ska kunna filtrera projekt efter kategori. Issue #3.
-	Användaren ska kunna filtrera efter en kategori i taget. Issue #4.
-	Det ska finnas minst 3 kategorier att filtrera efter. Issue #5.
### Teststeg:
1.	Starta applikationen och navigera till sidan där projekten visas.
2.	Kontrollera att det finns minst tre olika kategorier att filtrera projekten efter.
3.	Välj en kategori att filtrera efter, till exempel "Hälsa", genom att klicka på knappen med texten ”Hälsa”.
4.	Kontrollera att endast projekten som ungefär bör tillhöra kategorin "Hälsa" visas på sidan.
5.	Upprepa steg 3-4 för att testa filtrering efter varje tillgänglig kategori.
6.	Prova att filtrera efter flera kategorier samtidigt genom att klicka på de olika knapparna med kategorier efter varandra och verifiera att endast en knapp åt gången är markerad med en blå-grön färg.
7.	Testa att filtrera efter en kategori i taget och kontrollera att filtret återställs när en ny kategori väljs.
### Förväntat resultat:
-	Det bör finnas minst tre olika kategorier att filtrera projekten efter.
-	När en kategori väljs att filtrera efter, bör endast projekten som tillhör den valda kategorin visas på sidan.
-	Projekten som inte tillhör den valda kategorin bör vara dolda eller borttagna från visningen.
-	Filtret bör återställas när en ny kategori väljs att filtrera efter.

## Testfall 6 & 7 & 8  
-	Applikationen ska presentera sökresultat som matchar filtreringen i form av en lista med brickor. Issue #6.
-	Användaren ska kunna scrolla igenom en översikt av resultaten. Issue #7.
-	I resultatet ska varje projekt representeras av en bricka. Issue #8.
### Teststeg:
1.	Starta applikationen och navigera till sidan där projekten visas.
2.	Klicka på en av kategori-knapparna för filtrering.
3.	Kontrollera att resultatet visas i form av en lista med brickor.
4.	Verifiera att varje projekt representeras av en bricka i resultatet.
5.	Rulla igenom översikten av resultaten genom att scrolla nedåt.
6.	Kontrollera att flera brickor visas på skärmen samtidigt och att användaren kan se en översikt över resultaten.
7.	Upprepa steg 2-6 för att testa olika filtreringar och verifiera att resultaten presenteras som en lista med brickor, att användaren kan scrolla igenom resultaten och att varje projekt representeras av en bricka.
### Förväntat resultat:
-	Applikationen bör presentera filtreringsresultatet i form av en lista med brickor.
-	Varje projekt bör representeras av en bricka i sökresultatet.
-	Användaren bör kunna scrolla genom översikten av sökresultaten för att se flera brickor.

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

## Testfall 11 & 13
Issue #11: På en sida med information om ett specifikt projekt ska det finnas:
-	Bild som representerar projektet 
-	Överskrift/projektnamn 
-	Namn på organisationen som driver projektet 
-	Text med utförlig information om projektet (hämtad direkt från organisationens webbplats) 
-	Knapp angående att stödja projektet som tar användaren till organisationens sida för projektet

Issue#13: Applikationen ska möjliggöra vidare navigering till organisationernas egna sidor för att ge en donation.

### Teststeg:
1.	Starta applikationen, navigera till sidan ”Projekt” och klicka sedan på ett av projekten som visas.
2.	Kontrollera att sidan innehåller en bild som korrekt representerar projektet. (Output: Korrekt bild visas)
3.	Kontrollera att sidan innehåller en tydlig överskrift eller projektnamn som identifierar projektet. (Output: Korrekt överskrift/projektnamn visas)
4.	Kontrollera att sidan innehåller namnet på organisationen som driver projektet. (Output: Korrekt namn på organisationen visas)
5.	Verifiera att sidan innehåller en utförlig text med information om projektet. Denna information ska hämtas direkt från organisationens webbplats. (Output: Utförlig projektinformation visas från organisationens webbplats)
6.	Kontrollera att sidan har en tydlig knapp för att stödja projektet. (Output: Knapp för att stödja projektet finns)
7.	Klicka på stödja-knappen för att vidarebefordra användaren till organisationens sida för projektet. (Indata: Klickhändelse på stödja-knappen)
8.	Kontrollera att webbläsaren har navigerat till organisationens sida för projektet. (Output: Navigerad till sida för projektet) 
9.	Upprepa steg 1-8 för att testa olika specifika projekt och verifiera att sidorna innehåller korrekt information och att stödja-knappen leder till rätt donationsidor för respektive organisation.
### Förväntat resultat:
-	Informationssidan om ett specifikt projekt bör innehålla en bild som korrekt representerar projektet.
-	Informationssidan bör ha en tydlig överskrift eller projektnamn som identifierar projektet.
-	Informationssidan bör innehålla namnet på organisationen som driver projektet.
-	Informationssidan bör innehålla en utförlig text med projektinformation hämtad från organisationens webbplats.
-	Informationssidan bör ha en tydlig knapp för att stödja projektet.
-	När användaren klickar på stödja-knappen bör webbläsaren navigera till rätt donationsida för organisationen.

## Testfall 12
Issue #12: Från info-sidan om ett projekt ska användaren kunna backa för att komma tillbaka till filtreringsresultatet.

### Teststeg:
1.	Starta applikationen och navigera till sidan ”Projekt”.
2.	Klicka på en av knapparna ”Hälsa”, ”Jämställdhet” eller ”Utbildning” för att filtrera efter denna kategori.
3.	Klicka på ett projekt i filtreringsresultatet för att öppna info-sidan om projektet.
4.	Kontrollera att info-sidan om projektet visas korrekt.
5.	Verifiera att det finns en möjlighet för användaren att backa eller gå tillbaka till filtreringsresultatet.
6.	Klicka på backa-knappen eller använd webbläsarens backa-funktion för att navigera tillbaka.
7.	Kontrollera att användaren har framgångsrikt återvänt till filtreringsresultatet där de tidigare projekten visas.
### Förväntat resultat:
-	När användaren öppnar info-sidan om ett projekt ska det finnas en möjlighet att backa för att återvända till filtreringsresultatet.
-	När användaren använder backa-funktionen eller klickar på backa-knappen bör de navigera tillbaka till filtreringsresultatet där de tidigare projekten visas.

## Automatiskt test – Erikshjälpen Scraper
Det automatiska testet återfinns i serverkoden för Good Cause Finder, i filen scraper.test.js i mappen test. Det körs genom att köra kommandot ’npm run test’ i terminalen.

### Syfte:
Testet syftar till att verifiera om webbsidan https://erikshjalpen.se/vad-vi-gor/ innehåller element med klasserna "entries" och "entry", samt a-taggar med giltiga href-attribut. Detta test är viktigt för skrapningen av webbplatsen eftersom det säkerställer att de nödvändiga elementen och länkarna finns på plats. Det bidrar till att utveckla en pålitlig skrapningslösning och undvika felaktiga eller ofullständiga datautvinningar.

### Förutsättningar:
-	Testet körs med hjälp av Puppeteer och kräver en fungerande internetanslutning.
-	En kompatibel version av Puppeteer är installerad.

### Testdata: 
Inga specifika testdata behövs för detta test.

### Förväntat resultat:
-	Om det finns element med klassen "entries" på webbsidan.
-	Inom varje "entries"-element finns element med klassen "entry". 
-	Inom varje "entry"-element finns a-taggar med giltiga href-attribut. 
-	Värdet av "hasEntriesWithEntryAndHrefs" är true.

