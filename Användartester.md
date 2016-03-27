#Användartester

###[Test-rutiner](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation-och-testrutin)
referea t usecase, krav eller flera krav, datum, person(ålder, kön, datorvana)

### 1. Allmänt test utav design, layout och funktionalitet

**Vem testar?**<br/>
Gruppen, 2016-03-08

**Vad testas?**<br/>
Funktionalitet, layout/design. 

**Hypotes om hur det borde vara?**<br/>
Slutleveransen till kund närmar sig och vi måste "knyta ihop säcken" så att applikationen är så komplett som möjligt inför leveransen. Vid denna tidpunkt bör det mesta vara implementerat och bara mindre saker vara kvar att göra. 

**Hur upplevde användaren applikationen?**<br/>
Efter att vi gått igenom applikationen så kom vi fram till följande reflektioner: 
<br/>
* På dashbord läggs det till värden som beskriver antalet användare, nyheter, uppgifter m.m. som finns att läsa sen senast.<br/>
* Knapparna som återfinns längst ner på "första sidan" stylas om. 
<br/>
* Det diskuteras om att lägga till en knapp som ska fungera som en genväg för ex. tilläggning utav användare för admin.
<br/>
* För att vissa funktioner ska fungera behövs https avaktiveras.
<br/>
* Vi testar olika webbläsare, bla Chrome och det verkar funka överlag.
<br/>
* En användare ska kunna ändra sina egna uppgifter (tasks)
<br/>
* Startdatum och slutdatum på en uppgift ska kunna vara samma dag.
<br/>
* Sorteringen utav uppgifter ska ändras
<br/>
* Informations ikonen ska vara klickbar för mobilversionens skull, nu kan man bara dra musen över för att få fram info.
<br/>
* Ska ändra till en fast bredd på menyn
<br/>
* "Visa applikation"-knappen tas bort
<br/>
* Ändra hur sökningen sker, så att man kan söka på flera variabler, ex namn, senast anställd och e-post samt stigande eller fallande ordning.
<br/>
* Ändra antalet sökningarna per sida.
<br/>
* Mer lila färg, se över färgvalen överhuvudtaget 
<br/>
* Tillbaka-knappar tas bort, ersätts med mer diskreta


### 2. Allmänt test utav navigation och layout

**Vem tester?**<br/>
Emelie, en utomstående oberoende testperson, 2016-02-05

**Vad testas?**<br/>
Navigation, layout

**Hypotes om hur det borde vara?**<br/>
Layouten borde vara lättöverskådlig och harmonisk för ögonen, elementens färger ska harmoniera med varandra.
Navigationen ska vara utformat på ett sådant sätt att man hittar till sitt mål utan att behöva lägga en massa tid på att leta runt i applikationen.

**Hur upplevde användaren applikationen?**<br/>
_Navigation till det bestämda målet?_<br/>
A ville spontant till vänster meny först och det tog några sekunder innan a hittade knappen längre ner där det står "visa anställda".
När a fyllde i personuppgifterna tyckte a att personnumret borde bli rätt format från början utan att a ska behöva ändra på det själv. A fick göra om det några ggr innan det blev rätt.
När a hade fyllt i och registrerat sig hade a svårt att hitta sig själv bland alla anställda. A fick söka på exakt namn och fick ingen hjälp så som man får via ex. Google. A trodde först att a inte blivit registrerad. 
 
_Layouten?_<br/>
Knappen "tillbaka" satt på vissa ställen för långt ner på sidan. 
Menyn till vänster tyckte a hade bra färger men tyckte inte om det lila. 

### 3. Test av att lägga till nyheter

**Vem tester?**<br/>
Emelie, en utomstående oberoende testperson, 2016-03-10

**Vad testas?**<br/>
Att lägga till nyheter och ändra nyheter

**Hypotes om hur det borde vara?**<br/>

**Hur upplevde användaren testet?**<br/>
Titel måste vara minst 10 tecken lång<br/>
Det står "bodyn är fört kort (minimum är 20 tecken) när man skriver för lite tecken<br/>
Ett p visas längst ner<br/> 
När artikeln ska uppdateras så står det "skapa", borde stå "uppdatera" eller liknande<br/>


### 4. Test av att lägga till användare

**Vem tester?**<br/>
Emelie, en utomstående oberoende testperson, 2016-03-10

**Vad testas?**<br/>
Att lägga till användare och ändra användare

**Hypotes om hur det borde vara?**<br/>

**Hur upplevde användaren testet?**<br/>
Lösenordet sparas om man gör något fel, ska det vara så?<br/>
Det är dumt att det inte går att skriva in 19 i pnr.nr<br/>
När man skriver in fel e-post så valideras detta lustigt<br/>



### 5. Test av att lägga till arbetsuppgift

**Vem tester?**<br/>
Emelie, en utomstående oberoende testperson, 2016-03-10

**Vad testas?**<br/>
Att lägga till arbetsuppgift och ändra arbetsuppgift

**Hypotes om hur det borde vara?**<br/>

**Hur upplevde användaren testet?**<br/>
Startdatumet måste vara ett datum i framtiden på uppgifter<br/>
När man lägger till en uppgift med en användare och sedan försöker uppdatera denna så får man felmeddelande<br/>
Kan man inte radera uppgifter?<br/>

### 6. Test gällande tillgänglighet (färgblindhet)

**Vem tester?**<br/>
David Grenmyr (som har nästan o färgsyn gällande grönt och nedsatt gällande rött) 2016-03-18

**Vad testas?**<br/>
Hur applikationen fungerar för färgblinda användare

**Hypotes om hur det borde vara?**<br/>
Applikationen bör vara tillgänglig även för den användaren som är färgblind

**Hur upplevde användaren testet?**<br/>
Applikationen är utformad på så sätt att färgblinda inte borde ha några problem att kunna använda applikationen.
David beskriver att valideringsmeddelandena syns okej, då texten är mörkare än bakgrunden. 
Han har klickat runt i alla vyer, och det är egentligen bara en sak som han har svårt att se och det är "hantera" och copyrighttexten på menyn till vänster.
Det är bra att vi i vår Task vy förutom färger också använder text.
Ni har gjort det bra, appen är godkänd, nästan utan anmärkningar avslutar David.

**Dessa tester är gjorda utav: Martin**