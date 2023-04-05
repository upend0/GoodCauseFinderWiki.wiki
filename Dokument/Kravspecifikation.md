## Funktionella krav
- Det ska finnas projekt från minst 3 biståndsorganisationer
- Användaren ska kunna filtrera projekt efter kategori
- Användaren ska kunna filtrera efter en kategori i taget
- Det ska finnas minst 3 kategorier att filtrera efter
- Applikationen ska presentera sökresultat som matchar filtreringen i form av en lista med brickor
- Användaren ska kunna scrolla igenom en översikt av resultaten
- I resultatet ska varje projekt representeras av en bricka
- I ett projekts bricka ska det finnas:
  - Bild som representerar projektet
  - Överskrift/projektnamn
  - Namn på organisationen som driver projektet
  - Kort text om projektet (frivilligt)
- Användare ska kunna klicka på en bricka med ett projekt och komma till en sida med mer information om projektet
- På en sida med information om ett specifikt projekt ska det finnas:
  - Bild som representerar projektet
  - Överskrift/projektnamn
  - Namn på organisationen som driver projektet
  - Text med utförlig information om projektet (hämtad direkt från organisationens webbplats)
  - Knapp angående att stödja projektet som tar användaren till organisationens sida för projektet
- Från info-sidan om ett projekt ska användaren kunna backa för att komma tillbaka till filtreringsresultatet 
- Applikationen ska möjliggöra vidare navigering till organisationernas egna sidor för att ge en donation.

### Frivilliga funktionella krav
- Det ska finnas minst 7 kategorier att filtrera efter
- Användaren ska kunna filtrera efter flera kategorier samtidigt
- Användaren ska kunna filtrera efter region och/eller land
- Karta som visar var i världen projekten finns
  - Markörer som visar var projekt finns
  - Större markörer om det finns fler projekt
  - Kunna klicka på markören för att se vilka projekt som finns där

## Ickefunktionella produktkrav
- Prestanda: Applikationen ska ha snabb laddningstid och fungera smidigt för användarna.
  - Filtrerings-resultat ska laddas på mindre än 2 sekunder
  - Laddningstid och hastighet ska mätas genom att använda exempelvis Lighthouse
- Tillgänglighet: Applikationen ska vara tillgänglig för människor av alla funktioner, samt vara tillgänglig på olika enheter och webbläsare.
  - Applikationen ska testas för tillgänglighet genom att exempelvis använda aXe eller Wave
  - Applikationen ska testas i webbläsarna Chrome, Firefox, Edge och Safari.
  - Applikationen ska testas på skärmar med storlekar mellan 21 tum och 5 tum.
- Tillförlitlighet: Applikationen ska fungera stabilt och inte orsaka avbrott eller fel.
- Användarvänlighet: Systemet ska vara enkelt att förstå med en intuitiv och användarvänlig design 

## Organisationskrav
-	Utveckling sker med MERN-stacken
-	Utveckling sker i Visual Studio Code
-	Applikationen ska vara tillgänglig i olika webbläsare och på olika enheter
-	Versionshantering: Git ska användas för versionshantering.
-	Kodstandard: Applikationen ska följa en kodstandard för JavaScript enligt ESLint, med undantag för specifika behov.
-	Koddokumentation: All kod ska dokumenteras med JSDoc.

## Externa krav
-	Applikationen ska inte innehålla något diskriminerande eller kränkande material mot någon individ eller grupp.
-	Applikationen ska inte användas för att främja eller stödja olagliga eller skadliga aktiviteter.
-	Eventuell användardata som samlas in av applikationen ska användas på ett etiskt korrekt sätt och inte delas med tredje part utan användarens samtycke.
-	Applikationen ska följa gällande lagar och regler inom personuppgiftshantering, såsom GDPR, och användare ska informeras om vilka uppgifter som samlas in och hur dessa hanteras.
