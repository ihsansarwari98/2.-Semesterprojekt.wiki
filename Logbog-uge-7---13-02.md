# Logbog

## Nice to have
Vi startede med at diskutere de vigtigste krav fra casen. Derved kom vi frem til:
### Lav et krediteringssystem, hvor det er muligt at:
* Mulighed for at tilføje kredits til systemet, når en ny produktion er blevet lavet
* Mulighed for at kunne søge efter et program/serie og derudfra få en liste over de kredits der er knyttet til det
* Mulighed for at se roller på en givet person 
* Overskueligt og nemt-navigerbart interface

### Roller i programmet skal kunne:
* Admin
   * Tilføje, redigere og fjerne programmer
   * Oprette, redigere og fjerne brugere
   * Tildele producere til programmer
* Producer
   * Tilføje og fjerne kreditorer fra programmer de ejer
* Gæst
   * Se og navigere mellem programmerne og se deres kreditorer og roller

### Database
* Database med brugere
   * Type, navn uuid, password, brugernavn (eventuelt email)
* Database med produktioner
   * Titel, producer, genre, beskrivelse, type(film/serie), uuid
* Database med kreditorer/roller for de enkelte film
   * Navn, rolle, uuid

## Nice to have
* Program funktionalitet
   * Notifikationer (se overvejelser)
   * Eksportere date fra en given produktion i f.eks. XML/CSV/JSON, som det kan anvendes
* Database
   * EPG Database
   * Database med skuespillere og andre roller

## Overvejelser
### Vi diskuterede programmets startside, om det skulle starte med:
* Loginside, hvor man kan vælge at være en gæst eller at logge ind
* Liste over programmerne, hvor man så derefter kan vælge at logge ind

Her gik vi så med at vise listen over programmerne. Dette valg tog vi i forhold til, at det ville være mere brugervenligt for gæsterne at se programmerne med det samme. 

### Vi diskuterede omkring gæstens funktionalitet:
* Mulighed for at søge på producerer og kreditorer for at se hvilke programmer/serier de er med i?

Grundet vores fremgangsmåde til at lave databasen, besluttede vi os for ikke at implementere en søgemulighed for gæsten.

### Notifikationer
Vi diskuterede omkring vi skulle implementere notifikationer.

Her besluttede vi os for ikke at implementere det, da det ville fylde for meget i vores projekt.

## Spørgsmål til Rune
* Hvad er "Production ID" for programmerne. Er det navnet på programmet eller ID'et for det?
* Hvis det er et unikt ID, hvorfor skal producerne så have mulighed for at ændre i det?
* Hvordan ser vores scope ud i forhold til hvor meget vi kan nå at lave?