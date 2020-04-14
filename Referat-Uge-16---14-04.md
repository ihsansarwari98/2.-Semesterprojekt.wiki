Kommentar til klassediagrammet: 

	- Det ser rigtigt ud i forhold til at vi har en handler i persistance layer. 
	- Vi har en opad gående afhængighed som vi skal rettet. 
	- Hvis man siger getCredit(). Hvor bor den henne?
	- Persistance layeret har en afhængig opad på domain layeret, og det på man ikke have
	- Afhængighed skal gå ned ad
	- Main metode gør vi noget med App, det skal vi holde os fra, fordi den ikke gør andet end at starte. Opad gående afhængigheder er en "no no". 
	- Credit skal bruges alle steder eller skal entititen være på persistance layeret. 
	- Man kan depende på credit i domain. 
	- Vi skal returnere den på interface
	- Det vi har i domain layeret er entiteter. 
	- Vi viser en pakke i domain, som oftest er i persistance fordi de er data-bærer
	- Der hvor  det går alt, er hvis credit bor på domain layeret, så kan persistance ikke være afhængig af den
	- Man kan bruge et interface der hedder iCredit som skjuler den bagvedliggende entitet
	- Vi kan bruge interface til at vende afhængighederne. "Dependency ….. Hvad fanden hed det"
	- Entitet i persitance eller lave interfaces til dem
	- ENTITETERNE SKAL RYKKES NED
	- Vi behøver ikke at have en facade klasse der sørger for at providere alt viden
	- Han råder os til at lave handlers til alle entities 


	Generelt:
	- Vi må gerne kopiere de relevante ting fra inceptionsdokument til rapport, fordi det netop er os der har skrevet det
	
	Spørgsmål: 
	
	Skal vi skrive gruppen på de punkter fra inceptionsdokument, som vi har taget med videre? 
	- Det er en glemt ting "skibet er sejlet"
	
	Hvad skal vi gøre med oversigt over kode i rapporten? skal det i bilag?
	
	- Vi skal lave en oversigt over de pakker osv vi har, så det er en form for brugvejledning til at kigge igennem kildekoden. Til en vids grad en indholdsfortegnelse.
	
	Skal overskrifterne nummereres som set "03 krav i projektaflevering"?
	
	- Det er lones vision at det skal sættes op på den måde. Det er ikke noget man behøver at gå for meget op i det. Det er smart at holde sig til det Lone siger, men det er fint hvis vi har en bedre løsning. 
	
	Hvilke ting bør inddrages i forretningsanalyse? Skal vi være objektive i vores bedømmelse af TV2?

	- Det har den tilstand den har, men man kan implementere punkterne fra business casen i rapporten fra inceptionsdokument.
	- Man skal ikke relatere inceptionsdokument i forhold til projektet, men i rapporten er det en god ide. 

Til næste gang: 

	- Vi skal præsenterer vores iterationsresultater
	- Hvad har vi nået?
	- Hvad har vi ikke nået?
	- Vi skal vise vores program
	- Evaluering. 
	- Ellers kører vi klassisk vejledning, hvis der er mere tid.
	- Vi skal afleveres vores rapport og kørende kode fredag d. 24 april. Det er enten kl 12 eller 00. 
	
	
	
