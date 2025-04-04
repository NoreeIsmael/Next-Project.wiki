# Kravspecifikation

## 1. Indledning

### 1.1 Formål
- Lav et digitalisering af et spørgeskema for om hvordan elever klarer sig i skolepraktik.
- Det skal laves til NEXT Skolen for deres elever og instruktører.
- Det her projekt er lavet af Max Felding og Nicklas Helsberg.

### 1.2 Læsevejledning
- Kort beskrivelse af, hvordan kravspecifikationen er organiseret (f.eks. om det følger SPU-modellen eller en afart af denne).

## 2. Generel beskrivelse

### 2.1 Systembeskrivelse

**Hardwaren:**
- En eller to systemer til at køre Frontend og backend.

**Softwaren:**
- **Frontend:** Angular
- **Backend:** ASP.NET Web API
- **Autentifikation:** Active Directory
- **Database:** SQL Server

### 2.2 Programmellets funktion
- Systemet understøtter tre brugerroller: Administrator, elev samt lærer/instruktør.
- Login og autentifikation håndteres via Active Directory, hvor hver brugers rolle fastlægges som en del af en specifik gruppe.
- En administrator kan oprette, redigere og konfigurere spørgeskemaer, som både elever og instruktører skal besvare.
- Både elev og instruktør har mulighed for at besvare spørgeskemaerne og indsende deres svar til serveren.
- Derudover kan instruktøren gennem systemet se svar fra både elever og instruktører.
- Systemet tilbyder desuden interaktive dataflow-diagrammer og statusoversigter til effektiv visualisering af spørgeskemaer.

### 2.3 Programmellets begrænsninger
Systemet skal ikke tillade:
- Direkte ændringer af Active Directory-data.
- Offline adgang til spørgeskemaer – systemet kræver en internetforbindelse.

### 2.4 Brugerprofil
- En eller flere systemadministrator til at administrere systemet.
- En eller flere dataadministrator til at håndtere spørgeskema data.
- En eller flere instruktører til at svare på spørgeskemaet og se svar.
- En eller flere elever til at svare på spørgeskemaet.

### 2.5 Krav til udviklingsforløbet
- Eksisterende brugerprofiler i Active Directory eller lignende.
- Oprettelse af eller eksisterende Database/SQL Server.
- Oprettelse af eller eksisterende Webserver.
- Programmeringssprog som Typescript og C#.
- Dokumentation på opsætning, konfigurering og brug af systemet.

### 2.6 Omfang af kundeleverance
- Kunden får hele systemet og al dokumentation.

### 2.7 Forudsætninger
- En kontakt hos Next med IT-rådighed.

## 3. De specifikke krav

### 3.1 Definitioner
- Brugerinformation til håndtering af spørgeskema og systemadgang.

### 3.2 Funktionelle krav

**Spørgeskema-administration:**
- Dataadministrator kan oprette, redigere og slette spørgeskemaer.
- Tildeling af spørgeskemaer til relevante brugere.
- Spørgeskemadata lagres og kan opdateres i databasen.

**Autentifikation:**
- Brugere logges ind via Active Directory eller tilsvarende.

**Netværkskrav:**
- Nødvendige porte skal være åbne, hvis systemet er delt.

## 4. Eksterne grænseflade-krav

### 4.1 Bruger-grænseflade
- Krav til måden, programmet betjenes på (f.eks. menu, mus, tastatur).
- Forskellige brugeres rettigheder til brug af forskellige funktioner.

### 4.2 Hardware-grænseflade
- Hvordan de enkelte dele i systemet er hardwaremæssigt bygget sammen.
- I hvilken elektrisk form informationerne optræder.
