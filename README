# GaragePro – installationsanvisningar

## Filer
- index.html – själva appen
- config.js – Supabase-inställningar
- manifest.webmanifest – installationsstöd
- sw.js – cachehantering
- icon.svg – appikon

## Installation

1. Öppna GitHub och gå till repot garagepro.
2. Ladda upp filerna i projektets rotmapp.
3. Ersätt den aktiva index.html när den nya versionen är klar.
4. Låt index-backup.html vara helt orörd.
5. Kontrollera att GitHub Pages är aktiverat.
6. Öppna appens webbadress.

## Supabase

GaragePro använder ditt befintliga Supabase-projekt.

Projektets URL:
https://jbcpqzbnibidakmhhgvu.supabase.co

Appen använder följande tabeller:

- vehicles
- work_entries
- parts
- work_entry_parts
- reminders
- expenses
- documents

Storage-bucket:

garagepro-files

## Säkerhet

- Använd endast publishable/anon-nyckeln i config.js.
- Lägg aldrig in service_role-nyckeln i webbläsarkoden.
- Aktivera Row Level Security (RLS).
- Begränsa åtkomst till användarens egna poster.

## Backup

Exportera regelbundet en JSON-backup från GaragePro.

Förvara backupen separat från GitHub.
