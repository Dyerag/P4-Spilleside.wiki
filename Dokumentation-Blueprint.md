# Tidsplan

```mermaid
gantt

title Tidsplan
dateformat dd-mm-yy
axisformat %a %d-%m-%y
tickInterval 1week
excludes weekends
weekday monday

section Analyse
Tidsplan: 06-03-2025, 1d
afgrænsning: 06-03-2025, 1d

section Implementering - Database/API
Database: 05-26-25,  12d
JWT: 06-03-25, 6d
API: 3d

section Implementering - Spilside
Side: 06-10-25, 15d
JWT: 4d

section Implementering - spil
Grafik: 06-10-25, 3d
1st Spil: 6d
1st spil integration: 7d

section program Test kørsel
Med 1 spil: 3d

section ekskludering
Summer Ferie: 07-07-25, 15d

section Implementering - Efter ferie - Spilside
JWT: 07-28-25, 5d

section Implementering - efter ferie - spil
Andet Spil: 07-28-25, 7d
Andet spil integration: 6d
Tredje Spil: 7d
Tredje spil integration: 7d

```

# Plan

## Funktioner
Projektet involvere tre programmer: Single-Page Application(SPA), en API, og en Database). På SPA'en kan en bruger logge ind eller oprette sig, og man skal være logget ind, og ha' en gyldig token for at bruge siden.  
Når det er gjort, vil der være et bibliotek, ligesom på Y8 eller Friv, med simple spil. et spil kan vælges, hvorpå siden skiftes til en side med spillet indlejret, og det valgte spil kan spilles. Den score man får gemmes på databasen, og et scoreboard over de bedste scores og brugerne der opnåede dem kan ses. en board over egne scores kan også ses, med den bedste først, og en liste af alle andre scores fra senest til ældst.

API skal både gemme nyoprettede brugere i databasen, og godkende et login forsøg. Den skal også skabe jwt tokens til hver bruger.  
Udover det skal scores og den bruger der opnåede dem gemmes på databasen. De bedste scores og/eller en brugers egen scores kan hentes fra databasen.

Databasen holder på brugere, deres token, og alle scores de har fået. Datoen på hvornår en score var gemt bliver givet af databasen, så at en brugers scores med garanti kan sorteres fra senest til ældst.

## Afgrænsning
Som minimum skal projektet ha' database der holder på alle brugerne og deres score.  
En API til at kommunikere med databasen. API'en skal kunne gøre alle login/bruger operationer, og alle score operationer.  
Siden skal kunne oprette/login som bruger. Man skal også kunne vælge et spil og spille det, samt se de bedste eller alle sine egne scores.  
Mindst ét spil skal færdiggøres og lægges på siden.

## Rollefordeling
SPA: Azad, Dylan  
Database: Jakob  
API: Jakob  
Sikkerhed: Jakob, Azad  
Spil: Dylan  

### Forklaring
SPA:  
Azad er den primær ansvarlig for at design sidens grafik og implementere funktionalitet. Dylan har ansvaret for at tilføje spillene til siden, og sørge for at de virker, samt at spillet returnerer brugerens score.

Database:  
Jakob har til opgave at lave databasen via EF Core.

API:  
Imens Databasen laves, har Jakob også til ansvar at lave en API. Så data f.eks. score og bruger kan hentes og gemmes.

Sikkerhed:  
Jakob skal også tilføje en sikkerhed i form af en Identity context til API'en, så at jwt tokens kan bruges på siden. Azad implementere funktionalitet for de tokens til Siden.

Spil:  
Dylans job er at bygge de simple spil, der skal lægges på siden. Han skal også design(stjæle) grafikken til dem.

## Teknologier

* Angular

Angular bruges til at lave hjemmesiden der har spillene og viser de scores brugere har fået.

* SQL Server

Databasen der holder på brugere og deres score, vil blive lavet med SQL Server.

* EF Core

Entity Framework Core, og C# for den sags skyld, bruges til at skabe API'erne der lader spillesiden kommunikere med databasen, og kører processer der ikke er tilegnet siden eller databasen.

* JWT

Jason Web Token er vores valg af sikkerhed. Den lader systemet godkende at klienten er, hvem de siger de er.

* Unity

Unity bruges til at skabe de simple spil, som skal lægges på siden. Den kan åbenbart konvertere spillene til webGL, som kan ses som spilkode i html format.

* Visual Studio

VS Bruges som IDE til .NET, hvor EF Core køres og laver databasen. Den vil også bruges sammen med Unity for at kode objekterne.

* Visual Studio Code

VS Code bruges som IDE til Angular, hvor siden laves.

# Diagrammer

## Database Diagram

![db](https://github.com/user-attachments/assets/dca8be7b-bef1-49be-b53c-e91d49e19a56)

## Wireframe

![login 1](https://github.com/user-attachments/assets/5439df4c-b23f-4514-9c2f-5e8eed3f03aa)
![opret 2](https://github.com/user-attachments/assets/af935d69-c0d2-49e9-99bc-aa24cf963240)
![spille side 3](https://github.com/user-attachments/assets/d7a8f241-3ea4-4506-8617-017404462e7d)
![spil 4](https://github.com/user-attachments/assets/a78b0318-f1b6-4d34-ab50-2fa721d29487)
![score 5](https://github.com/user-attachments/assets/cff76787-276a-496c-9f28-85ed0bdef701)

## Flowdiagram

![Blank diagram 3](https://github.com/user-attachments/assets/3f18e224-d327-4ae2-993c-f2798d19838e)

# Spil

## Valgte Spil

Vis det kan nås, vil der være tre spil på siden, men til at starte med vil der kun laves ét. Det er for at sørge for siden kan nå at laves, og vise funktionalitet. Grafikken til de to andre sider vil derfor ikke laves til de to andre, indtil at den først er færdig.  

Det første Spil vil være Flappy Bird. Grafikken kan findes
[her](https://github.com/Dyerag/P4-Spilleside/tree/main/Grafik/Flappy%20bird),
og videoen der bruges til at lave den er
[her](https://www.youtube.com/watch?v=XtQMytORBmM).

Det næste spil er Blockade (snake). Her er
[grafikken](https://github.com/Dyerag/P4-Spilleside/tree/main/Grafik/Blockade)
til spillet, og den
[video](https://www.youtube.com/watch?v=U8gUnpeaMbQ)
jeg følger.

Det sidste spil er Tetris.
Fulgt [video](https://www.youtube.com/watch?v=ODLzYI4d-J8)
og 
brugt [grafik](https://github.com/Dyerag/P4-Spilleside/tree/93f1829f49c5af2c36936b70e2d7a8e2a52a40d7/Grafik/Tetris).