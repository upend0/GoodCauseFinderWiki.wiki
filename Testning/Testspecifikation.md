## Testfall 2 
Det ska finnas projekt från minst tre biståndsorganisationer. Issue #2.
### Teststeg:
1.	Starta applikationen och navigera till sidan där projekten visas.
2.	Kontrollera att det finns minst tre olika biståndsorganisationer representerade bland projekten. Namnet på organisationen ska stå på varje projekts bricka.
3.	Kontrollera att varje biståndsorganisation har åtminstone ett projekt presenterat.
### Förväntat resultat:
-	Antalet biståndsorganisationer representerade bland projekten bör vara minst tre.
-	Varje biståndsorganisation bör ha åtminstone ett projekt presenterat.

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

