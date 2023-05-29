## Översikt
Applikationen består av en frontend som hämtar data från en backend. Backenden i sin tur hämtar data från en databas och även skrapar information från olika biståndsorganisationers sidor. All insamlad information sparas sedan i databasen.

## Frontend
Frontend-delen av applikationen är utvecklad med React, JavaScript och Bootstrap. Detta ger en responsiv och interaktiv användargränssnittsupplevelse. Frontend kommunicerar med backend via API-anrop för att hämta och visa data till användarna.

## Backend
Backend-delen av applikationen är utvecklad med JavaScript och använder även Mongoose och Express. Backenden tar emot förfrågningar från frontenden och hanterar dem genom att skicka förfrågningar till databasen för att hämta data. Backenden är också ansvarig för att skrapa biståndsorganisationers sidor för att samla in information om deras projekt. För att genomföra skrapningen används Puppeteer.

## Databas
Applikationen använder MongoDB Atlas som databas. MongoDB Atlas är en molnbaserad databas som erbjuder skalbarhet, flexibilitet och enkel administration. Valet av MongoDB Atlas möjliggör hantering av data i realtid och erbjuder även möjligheter för att skala upp applikationen vid behov.

## Informationsflöde
1.	Backenden ser till att biståndsorganisationernas sidor skrapas en gång i veckan för att hålla informationen om deras projekt uppdaterad. Detta uppnås genom att schemalägga en skrapningsprocess, där Puppeteer används för själva skrapandet. Backenden initierar och övervakar skrapningen för att säkerställa att den körs regelbundet och hämtar den senaste informationen från organisationernas sidor.
2.	Den skrapade informationen lagras i databasen för att vara tillgänglig för användaren. När skrapningen avslutas extraherar backenden relevanta data från webbsidorna och sparar dem i databasen. Genom att spara informationen i databasen blir den tillgänglig för efterföljande förfrågningar och användning av applikationen.
3.	När användaren interagerar med frontend-delen av applikationen skickar den förfrågningar till backenden via API-anrop för att hämta data om antingen alla projekt eller om ett specifikt projekt.
4.	Backenden utför nödvändiga databasfrågor för att hämta den begärda informationen från databasen. 
5.	Sedan returnerar backenden den efterfrågade datan som svar på användarens förfrågan. Data överförs i JSON-format för att vara läsbart och lätt att hantera.
6.	När frontend tar emot svaret från backenden renderar den den hämtade datan och visar den för användaren i användargränssnittet. Frontend använder React-komponenter och Bootstrap för att strukturera och visa informationen på ett användarvänligt sätt. Användaren kan då interagera med den presenterade datan.

Genom detta informationsflöde garanteras att användarna får tillgång till uppdaterad information om biståndsorganisationernas projekt. Skrapningen säkerställer att den lagrade informationen är aktuell och regelbundet uppdaterad. Användarna kan sedan anropa backenden för att hämta och visa den relevanta informationen baserat på sina behov.

## Arkitekturdiagram

![Arkitektur - Good Cause Finder](/Dokument/GCF-akitektur.jpg)

## Sammanfattning
Applikationen består av en frontend som kommunicerar med en backend via API-anrop. Backenden använder JavaScript, Mongoose och Express för att hantera förfrågningar och datahantering. Databasen som används är MongoDB Atlas, och skrapning av biståndsorganisationers sidor utförs med hjälp av Puppeteer. Denna arkitektur möjliggör en effektiv och skalbar hantering av dataflödet i applikationen.
 