# Plan

## Funktioner
Projektet involvere et program der består af en Single-Page Application(SPA), hvorpå en bruger kan logge ind eller oprette sig. Derefter vil der være et bibliotek, ligesom på Y8 eller Friv, med simple spil. et spille kan vælges, hvorpå man "går til en ny side" (teknisk set bliver den nuværende side omskrevet med nye komponenter, men det er simplere og mere forståeligt at sige det er en ny side) og kan spille det valgte spil. Den score man får 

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