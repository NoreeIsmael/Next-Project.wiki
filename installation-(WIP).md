# Afhængigheder og Forberedelse

Før du bygger softwaren, skal du sikre dig, at du har installeret og downloadet følgende afhængigheder:

## Angular-afhængigheder:
- **Node.js/NPM:** Kræves for at køre JavaScript uden for browseren.
- **Angular CLI:** Kommando-værktøj til at administrere Angular projekter.
- **NPM packages:** Sørg for, at alle nødvendige packages er hentet (brug kommandoen: `npm install`).

## ASP.NET Web API-afhængigheder:
- **.NET SDK:** Installer den korrekte version af .NET SDK.
- **NuGet packages:** Hent de nødvendige pakker til projektet (brug kommandoen: `dotnet restore`).

# Bygning af softwaren

Når alle afhængigheder er installeret, og nødvendige packages er downloadet, er du klar til at bygge projektet.

## Angular:
1. Åbn kommandoprompten i mappen med dine Angular source-filler.
2. Kør kommandoen: `ng build`
3. Mappen `dist` har nu de færdigbyggede filer.
4. I mappen `src/environments` findes miljø-filer for hjemmesiden. Sørg for, at indstillingen for brug af "Mock data" er sat til `false` for en rigtig/produktionsversion.

## ASP.NET Web API:
1. Åbn kommandoprompten i mappen med dit ASP.NET Web API-projekt (alternativt brug Visual Studio).
2. Kør kommandoen: `dotnet publish API --sc true --runtime win-x64`

# Konfigurering

## ASP.NET Web API:
- En konfigurationsfil bliver oprettet under kørsel af API-serveren, hvis ingen eksisterende fil bliver fundet.

## Database:
- **ConnectionString:** En SQL ConnectionString der specificerer, hvor og hvordan API’et skal forbinde til SQL serveren.

# Server

## Opsætning af Webserver (IIS) til Angular + API

### 1. Server Forudsætninger
- **Operativsystem:** Brug en Windows Server.
- **Active Directory (AD):** Download en Active Directory som normal.

#### IIS Installation:
1. Åbn Server Manager.
2. Klik "Add Roles and Features".
3. Følg guiden, vælg "Web Server (IIS)" under "Server Roles", og fuldfør installationen med standardindstillingerne.

### 2. Forberedelse af applikations filer
Før du konfigurerer IIS, skal dine byggede applikations filer være klar:
- **Opret en Hovedmappe:** Lav en central mappe til projektet, f.eks. `C:\Questionnaire`.
- **Placér Filerne:**
  - **Hjemmeside (Angular):** Læg de byggede Angular-filer (fra `dist`-mappen) i en undermappe, f.eks. `C:\Questionnaire\wwwroot`.
  - **API (.NET):** Læg de publicerede .NET API-filer i en separat undermappe, f.eks. `C:\Questionnaire\api` eller `server`.

### 3. Konfiguration i IIS Manager
Åbn Internet Information Services (IIS) Manager for at opsætte hostingen:

- **Opret Website:**
  1. Højreklik på "Sites" -> "Add Website...".
  2. **Site name:** Giv det et navn (f.eks. "spørgeskemaApp").
  3. **Physical path:** Peg på mappen med dine hjemmesidefiler (`C:\Questionnaire\wwwroot`).
  4. **Resultat:** Dette gør hjemmesiden tilgængelig på websitets rod (`/`).

- **Opret API Application:**
  1. Højreklik på det nye website ("spørgeskema") -> "Add Application..."
  2. **Physical path:** Peg på mappen med dine API-filer (`C:\Questionnaire\api`).
  3. **Application Pool:** Vælg/opret en passende Application Pool (ofte "No Managed Code" til .NET Core/5+). Klik OK.
  4. **Resultat:** Dette gør API'en tilgængelig på stien `/api` (Angular-fronten forventer typisk dette).

### 4. Nødvendige Installationer på Serveren
Sørg for, at følgende er installeret på serveren, for at alt virker:

- **.NET Hosting Bundle:**  
  - **Hvorfor?** Nødvendigt for at IIS kan køre din .NET API.
  
- **URL Rewrite Module:**  
  - **Hvorfor?** Det kræves for, at Angular-routing virker korrekt, især ved genindlæsning af sider på dybe links (f.eks. `eksmpel.dk/en-side`). Ellers får man typisk 404-fejl.
  
- **CORS Håndtering (Hvis nødvendigt):**  
  - **Hvorfor?** Kan være nødvendigt for, at browseren tillader kald fra hjemmesiden (frontend) til API'en (backend), selvom de hostes på samme site.

### 5. Opret Struktur i Active Directory (OU og Grupper)
For at applikationen kan kende forskel på brugertyper, skal du lave en struktur i Active Directory (AD).

#### Lav en OU (Organizational Unit):
1. Åbn "Active Directory Users and Computers".
2. Find et passende sted i dit domæne.
3. Højreklik -> New -> Organizational Unit.
4. Giv den et navn, du kan genkende, f.eks. `NextApp` eller `spørgeskema`. Klik OK.

#### Lav Sikkerhedsgrupper:
1. Gå ind i den OU, du lige har lavet.
2. Højreklik -> New -> Group.
3. Lav mindst disse tre grupper (med "Global" scope og "Security" type):
   - Elever
   - Instruktører
   - DataAdministratorer
4. Navne skal også blive puttede i config mappen, så programmet ved det.
5. Der skal også være en bruger, som programmet bruger til at få data med.

#### Tilføj Brugere til Grupperne:
- Placér de relevante brugerkonti i de grupper, de tilhører (elever i Elever, osv.). Brugerne kan også ligge i NextApp OU'en eller en undermappe.
