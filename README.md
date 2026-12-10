# GaragePro – installationspaket

## Innehåll
- `index.html`: appen
- `manifest.webmanifest`: metadata för installation som webbapp
- `sw.js`: cache/offline-stöd
- `icon.svg`: appikon

## Viktigt om lagring och integritet
GaragePro sparar uppgifter lokalt i webbläsarens localStorage på den enhet och webbläsare där appen används. Det finns ingen server, inget konto och ingen automatisk synkning mellan enheter. Dokument sparas som data-URL i lokal lagring; stora filer kan därför snabbt fylla webbläsarens lagringsutrymme. Håll dokument små och exportera/ta backup regelbundet.

## Publicera för iPhone-installation
För att kunna installeras på iPhone som webbapp måste appen publiceras på en HTTPS-adress. Lägg upp samtliga filer i samma katalog på en statisk webbhost som stöder HTTPS (t.ex. GitHub Pages eller Netlify). Ingen backend behövs för den här lokala versionen.

## Installera på iPhone
1. Öppna den publicerade HTTPS-adressen i Safari.
2. Tryck på Dela.
3. Välj `Lägg till på hemskärmen`.
4. Bekräfta med `Lägg till`.

## Säkerhetskopiering
Du kan exportera och importera en JSON-backup från fliken Sök allt. Backupen innehåller även bifogade filer och kan bli stor. Radera inte webbläsardata och byt inte enhet utan att först säkra uppgifterna. För flera enheter och automatisk backup krävs en separat backend/databas och autentisering.
