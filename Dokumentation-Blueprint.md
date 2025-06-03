# Plan

## Funktioner
Projektet involvere tre programmer: Single-Page Application(SPA), en API, og en Database). På SPA'en kan en bruger logge ind eller oprette sig, og man skal være logget ind, og ha' en gyldig token for at bruge siden.  
Når det er gjort, vil der være et bibliotek, ligesom på Y8 eller Friv, med simple spil. et spil kan vælges, hvorpå siden skiftes til en side med spillet indlejret, og det valgte spil kan spilles. Den score man får gemmes på databasen, og et scoreboard over de bedste scores og brugerne der opnåede dem kan ses. en board over egne scores kan også ses, med den bedste først, og en liste af alle andre scores fra senest til ældst.

API skal både gemme nyoprettede brugere i databasen, og godkende et login forsøg. Den skal også skabe jwt tokens til hver bruger.  
Udover det skal scores og den bruger der opnåede dem gemmes på databasen. De bedste scores og/eller en brugers egen scores kan hentes fra databasen.

Databasen holder på brugere, deres token, og alle scores de har fået. Datoen på hvornår en score var gemt bliver givet af databasen, så at en brugers scores med garanti, kan sorteres fra senest til ældst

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

## Database Diagram

![db](https://github.com/user-attachments/assets/dca8be7b-bef1-49be-b53c-e91d49e19a56)

## Wireframe

![1 login](https://github.com/user-attachments/assets/6d03cbf7-22d4-4802-bb1c-b33e1397b986)

![2 opret](https://github.com/user-attachments/assets/3b710b7e-805a-43aa-a8c9-c2c7ea8f1457)

![3 spille side](https://github.com/user-attachments/assets/9dba1bcd-cb19-4a74-8b1d-7067167abaf8)

![4 spil](https://github.com/user-attachments/assets/e3c4e99f-4959-4770-97ad-341f7083d8d0)

![5 score](https://github.com/user-attachments/assets/4d7d8724-a3f6-4f9f-95eb-e0b528e0dd83)

## Flowdiagram

![Blank diagram 3](https://github.com/user-attachments/assets/3f18e224-d327-4ae2-993c-f2798d19838e)

