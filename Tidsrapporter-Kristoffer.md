#Sammanlagd tid
|Iteration(vecka)|Skattad tid|Verklig tid|
|----|-------|------|
|1 (v.4)|20 timmar|20.5 timmar|
|2 (v.5)|20 timmar| 19.5 timmar|
|3 (v.6)|20 timmar| 20.5 timmar|
|4 (v.7)|20 timmar| 19.5 timmar|
|5 (v.8)|20 timmar| 19.5 timmar|
|6 (v.9)|20 timmar| 20.5 timmar|
|7 (v.10)|20 timmar| 23 timmar|
|8 (v.11)|20 timmar| 26 timmar|
|Avslutsvecka (v.11)|13 timmar|10 timmar|
|Sammanlagt||**176 timmar**|

Jag delar ansvar över tekniken på backend med Alex. Det innebär att jag huvudsakligen jobbar med Ruby och skriver kod på serversidan. Jag har också ansvar över testerna. Det innebär att jag ser till så att arbetsflödet med tester fungerar så smidigt som möjligt, och håller ett extra öga på applikationens testsvit.


## _Vecka 4_
|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|----|----|-------|------|----------:|----------:|
|----|Möte|Handledning|Klart|0.5 timme|1 timme|
|----|Teknik|Research och beslut om teknik|Klart|2 timmar| 1 timme|
|----|Möte|Kundmöte|Klart|1 timme| 2.5 timmar |
|----|Dokumentation|Egen tidsrapport|Klart|0.5 timme|0.5 timme|
|----|Dokumentation|Vision och risklista|Påbörjat|2 timmar| 1 timme |
|----|Dokumentation|Kravlista|Påbörjat|1 timme| 0.5 timme |
|----|Dokumentation|Domänmodellering|Klart|0.5 timmar| 0.5 timmar |
|----|Teknik|Skapa projekt, skriva guide för installation|Klart|1 timme|1 timme|
| 1.1 |Implementation|Inloggningssystem| Klart|6 timmar|3 timmar|
| 1.1 |Testning|Inloggningssystem|Klart|4 timmar|2.5 timmar|
| 1.3 |Implementation|Administrationsgränssnitt| Klart |1 timme|1.5 timmar|
| 1.3 |Testning|Administrationsgränssnitt| Klart |1.5 timmar| 2 timmar |
|----|Teknik|Publicering av första iterationen (heroku)|Klart|4 timmar| 1 timme|
|----|Teknik|Research om många-till-många relationer i rails|Klart| 1.5 timmar | 1.5 timmar |
|----|Teknik|Research om XSS i rails| Klart | 1 timme | 1 timme |
|----|**Sammanlagt**|||**20 timmar**| **20.5 timmar**|

Vecka 4 var den första veckan som vi kunde börja implementera. Vi hade lite svårt att greppa vad projektet handlade om under uppstartsveckan, men under vårt första kundmöte på tisdagen klarnade det en hel del. Utöver implementationen sysslade jag en del med teknisk "administration", exempelvis publicering av applikationen och strukturering av testerna.

## Vecka 5

|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Möte|Handledning|Klart|0.5 timme| 0.5 timme|
|2.1 | Implementation |Skapa kom ihåg mig funktionalitet|Klar|5 timmar| 6 timmar |
|2.1 | Testning |Enhetstester för kom ihåg mig |Klar|2 timmar| 3 timmar |
|1.4 | Implementering | Skapa uppladdning + editering av nyheter | Klart |6.5 timmar| 3 timmar |
|1.4 | Testning | Testa uppladdning av nyheter | Klart |3 timmar|1 timme|
|-|Möte|Kundmöte|Klart|2 timmar|1 timme|
|-|Presentation|Inception milstolpspresentation|Klart|2 timmar|2 timmar|
|-|Dokumentation|Skriva klart vision + annan dokumentation|Klart|1 timme|1 timme |
|-|Dokumentation|Peer review|Typ klart|1 timme|1.5 timmar|
|**Sammanlagt**||||**20 timmar**|**19.5 timmar**|

Denna vecka var tanken att jag huvudsakligen skulle jobba med "kom ihåg mig"-funktionen och nyhetssystemet. Det gick väldigt smidigt med nyheterna, och det tog därför kortare tid än planerat. Jag lade lite mer tid på "kom ihåg mig"-funktionen för att få det så stabilt som möjligt, och testade det ordentligt. Det fanns också en del dokumentation att skriva denna vecka, som vi gemensamt i gruppen jobbade med.

## Vecka 6

|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Implementation|Nya fält/information till användare|Klart|2 timmar| 2.5 timmar|
|-|Testning|Nya fält/information till användare|Klart|2 timmar| 3.5 timmar|
| - | Möte |Handledningsmöte| Klart |0.5 timmar| 0.5 timmar |
|-| Implementation |Utbildningar till användare|Klart|5 timmar| 3 timmar |
|-| Buggfix |Valideringsbugg i ajaxformuläret för utbildningar|Klart|1 timme| 2.5 timmar |
|-| Buggfix |Åtkomstkontroll för oinloggade användare|Klart|0.5 timmar| 0.5 timmar |
|-| Implementation |Kontaktperson för användare |Klart|2 timmar| 5.5 timmar (!) |
|-| Omstrukturering |Ändrade hur namn används för användare |Klart|2 timmar| 2.5 timmar |
|1.6 | Implementering | Jobba med skapande av statistik | Ej påbörjat |6 timmar|-|
|1.7 | Implementering | Jobba med statistik-CMS | Ej påbörjat |4 timmar|-|
|1.7 |Testning| Testa statistik-cms|3 timmar|-|
|**Sammanlagt**||||**20 timmar**|**20.5 timmar**|

Hade lite problem med att få till kontaktpersonen på ett snyggt sätt. Det var svårt att få valideringen att fungera bra med nästlade resurser, men det löste sig till sist. Stötte på ett problem med valideringen i formuläret för utbildningar. Jag hade gjort det som ett AJAX-formulär och en bugg uppstod där fel JavaScript exekverades vid valideringsfel. En del tid har lagts på att försöka fixa det.

Tanken var att vi skulle komma igång med statistiken denna vecka. Det var en del som behövde ändras och fixas med användarna, så tiden gick åt till detta istället, och statistiken skjuts till en kommande iteration.

## Vecka 7

|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Möte|Handledning|Klart|0.5 timme|0.5 timme|
|-|Möte|Kundmöte|Deltog ej|2 timmar|-|
|1.7 |Implementation|Implementation av uppgifter (tasks)|Påbörjat|9 timmar|7.5 timmar|
|1.7|Implementation|jQuery-sök av användare när man lägger till task|Klart|Spontant|3.5 timmar|
|1.7|Testning|Testning av uppgifter (tasks)|Ej påbörjat|8 timmar| 3.5 timmar |
|-|Buggfix|Fix med översättning/lokalisering|Klar|Spontant|1 timme|
|-|Fix|Fix med navigering/routes|Klar|Spontant|1 timme|
|-|Fix|Fixat issues med flashmeddelanden|Klar|Spontant|1 timme|
|-|Publicering|Löste problem med statiska resurser på heroku|Klar|Spontant|1.5 timme|
|**Sammanlagt**||||**20 timmar**|**19.5 timmar**|

Under denna iteration har jag framförallt jobbat med implementering och testning av uppgifts-modulen. Det tog en del tid, speciellt med noggrann testning, men jag fick ändå en del tid över. Jag passade på att göra en liten sökningsfunktion bland användarna när man skapar en uppgift, så att jag kunde bidra med runt 20 timmar ändå.
  
Jag missade tyvärr kundmötet, men har blivit uppdaterad om vilken feedback vi fick där. Har också lagt lite tid på att fixa buggar och små problem denna vecka, så att applikationen känns mer stabil.

## Vecka 8

|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Möte|Handledning|Klart|0.5 timmar|0.5 timmar|
|-|Dokumentation|Skriva peer-review|Klart|2 timmar|2 timmar|
|-|Möte|Kundmöte|Klart|2 timmar|1 timme|
|1.1 |Implementation|Säkra åtkomst av resurser från oinloggade|Klart|2 timmar| 1 timme |
|1.8 |Implementation|Fylla i checkboxar vid editering av uppgifter|Klart|2 timmar|0.5 timme|
|1.8 |Implementation|Göra om sökning av användare i taskvy så att checkboxarna kan vara ifyllda|Klart|2 timmar|1.5 timme|
|1.7 |Implementation|Färdigställa editering av tasks|Klart|Spontant|1.5 timmar|
|1.7 |Test|Färdigställa testning av tasks|Klart|1.5 timmar|2 timmar|
|1.3 |Test|Integrationstest av admin och artiklar|Klart|2 timmar|2 timmar|
|1.3 |Test|Integrationstest av admin som söker användare|Klart|2 timmar|1 timme|
|Issue #147|Fix|Översättning för enums|Klart|1 timme|1.5 timme|
|1.7 |Buggfix|Fixade bugg med tillägning av task|Klart|Spontant|2 timmar|
|1.7 |Buggfix|Länkar och access control|Klart|Spontant|1 timme|
|1.7 |Test|Integrationstest av admin som hanterar tasks|Klart|0.5 timmar|2 timmar|
|**Sammanlagt**||||**20 timmar**|**19.5 timmar**|

Jag hittade en bugg vid det sista integrationstestet, där man inte kunde ta bort användare som är kopplade till en uppgift. Därför tog det lite längre tid än planerat, då tiden för fixandet av buggen räknades med.

I övrigt har jag jobbat mycket med integrationstester, och buggfixar som har uppkommit vid testningen.

Under kundmötet kom det fram att kunden vill att vi ska prioritera hanteringen av dokument, för styrdokument och liknande. Därför blir vecka 9 antagligen lite annorlunda än planerat, då vi hade tänkt att spendera mycket tid på att jobba med rollsystemet.

## Vecka 9

|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Möte|Handledning|Klar|0.5 timmar|1 timme|
|-|Möte|Kundmöte|Inställt|2 timmar|-|
|-|Dokumentation|Fixa dokumentation efter tobbes feedback|Klart|1.5 timmar| 1 timme|
|-|Dokumentation|Klassdiagram i UML|Klart|1.5 timmar|2 timmar|
|2.2 |Implementation|Tillägning av dokument|Ej påbörjat|3 timmar|-|
|2.2 |Implementation|Filtrering av dokument|Ej påbörjat|3 timmar|-|
|2.2|Testning|Testning av tillägning av dokument|Ej påbörjat|2 timmar||
|1.9 |Implementering|Modeller och migrationer för roller|Klart|1.5 timmar|1.5 timmar|
|1.9 |Implementering|Ändringar i vy och controller för roller|Klart|1 timme|1.5 timme|
|1.9 |Fix|Fixa buggar och testfel som uppstod med rollerna|Klart|1 timme|1 timme|
|1.9 |Test|Test av rollers privilegier|Klart|1 timme|1 timme|
|1.9 |Design|Checkboxar istället för dropdown för roller|Klart|Spontant|1.5 timmar|
|1.9 |Design|Tooltips för att förklara roller|Klart|Spontant|1 timme|
|1.9 |Fix|Fixa tester, seeds och access control efter rollerna|Klart|Panikspontant|1.5 timmar|
|4.4 |Test|Manuellt XSS-test|Klart|Spontant|1.5 timmar|
|David Grenmyr!|Implementering|AJAX-sortering av användare|Klart|Spontant|2.5 timmar|
|-|Deployment|Fixa problem med heroku och statiska resurser|Klart|Spontant|2 timmar|
|-|Test|Förbättrat och lagt till nya modelltest|Klart|Spontant|1.5 timmar|
|**Sammanlagt**||||**20 timmar**|**20.5 timmar**|

Vi löste rollsystemet utan några problem, så jag har haft en del tid över denna iteration, till att fixa med testerna så att systemet är så stabilt och testat som möjligt. Jag har lagt tid på att göra både enhetstester och ett manuellt XSS-test. Jag passade också på att göra en AJAX-sortering på användarnas indexsida, baserat på feedback från vår handledare.

Kundmötet ställdes in, på grund av att vi inte hade något speciellt att diskutera med henne. Vi har också haft problem med att kunden skulle skicka mallar på hur styrdokument ska se ut, men detta har hon inte gjort. Därför har mindre tid än planerat lagts på dokumenthantering i systemet.

# Vecka 10

|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Möte|Handledning|Klar|0.5 timmar|0.5 timmar|
|-|Implementation|Länkar till statistik|Klart (inte gjort av mig)|↑Rester| h|-|
|-|Implementation|Länkar till lägga till uppgifter|Klart (inte gjort av mig)|↑Rester| h|-|
|-|Databas|Uppdatera seeds|Klart|1 timme|2 timmar|
|1.7 |Implementation|Date-picker i tasks|Ersatt med regex|2 timmar|2 timmar|
|Heroku|Deployment|Problem med PostgreSQL|Klart|1 timme|1 timme|
|[#224](https://github.com/ev-konsult/ledningssystem/issues/224), [250](https://github.com/ev-konsult/ledningssystem/issues/250)|Fix|Fixat mindre issues|Klart|Spontant|1 timme|
|-|Databas|Migrationsfix|Klart|Spontant|1 timme|
|Alla baskrav|Test|Manuellt systemtest med gruppen|Klart|2 timmar|4 timmar|
|-|Dokumentation|Fix med kommentarer i kod|Klart|Spontant|0.5 timmar|
|1.1 |Implementation|Referentiell integritet när man tar bort användare|Klart|2 timmar|2 timmar|
|1.7 |Fix|Bug i prioritering|Klart| 0.5 timmar|0.5 timmar|
|1.3 |Implementation|Ajax-formulär för användare|Klart|1 timme|3.5 timmar|
|1.3|Fix|Fix för DOM-uppdatering vid ajax-formuläret|Klart|Spontant|1 timme|
|1.3 |Fix|Buggfix för ajax-sökning av email|Klart|Spontant|2 timmar|
|2.7 |Test|Controllertest av utbildningar|Klart|1.5 timmar|2 timmar|
|**Sammanlagt**||||**20 timmar**|**23 timmar**|

Denna vecka har mycket av min tid lagts på buggfixar och ändringar som har uppkommit under arbetet. Frontend (Joakim) ville att formuläret för inläggning skulle flyttas in i admins dashboard och göras med AJAX istället. Det tog en hel del tid att fixa men det blev en snygg lösning till slut. 

Senare i veckan hade vi ett systemtest med gruppen, där vi satt ned och noggrant gick igenom systemets funktionella baskrav. Under den sessionen hittades många ytterligare saker som skulle fixas och ändras. 

I samband med veckans deployment till heroku hittades också problem som jag behövde fixa. Det var problem med migrationer som fungerade lokalt med SQLite men inte med PostgreSQL på Heroku. Det visade sig vara en kolumn som inte kunde ändras direkt från sträng till integer i PostgreSQL, så jag löste det med lite migrationsfix.

Därför har denna veckan varit lite stökig och oorganiserad. Slutresultatet blev iallafall bra och systemet börjar kännas färdigt för leverans. Under kommande vecka ska vi finslipa och testa ordentligt så att allting är så bra som möjligt.

# Vecka 11

|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Möte|Handledning|Klar|0.5 timmar|1 timme|
|-|Dokumentation|Peer review construction|Klar|2 timmar|2 timmar|
|-|Dokumentation|Uppdatera klassdiagram|Klar|0.5 timmar|0.5 timmar|
|-|Presentation|Powerpoint till slutpresentationen|Klar|3 timmar|3 timmar|
|-|Presentation|Slutpresentation|Klar|3 timmar|3 timmar|
|1.9|Test|Integrationstest av användarprivilegier|Klart|2 timmar|2.5 timmar|
|1.3|Test|Test av sortering av användare|Klart|1 timme|2.5 timme|
|1.7|Fix|Paginering, bug vid förändring utav uppgifters statusar|Klart|1 timme|2 timmar|
|Issue [#329](https://github.com/ev-konsult/ledningssystem/issues/329)|Test|Färdigställa testdokumentation|Klart|1 timme|1.5 timmar|
|4.3|Test|CSRF experiment/test|Klart|Spontant|1 timme|
|3.4|Test|Test att admin/användare har olika sidebars|Klart|1.5 timmar|2 timmar|
|-|Dokumentation|Uppdatera teknisk specifikation|Klart|0.5 timmar|0.5 timmar|
|Issue [#340](https://github.com/ev-konsult/ledningssystem/issues/340)|Fix|Fixa flash och översättning|Klart|1 timme|2 timmar|
|1.4|Test|Testa sökning av nyheter|Klart|2 timmar|2.5 timmar|
|**Sammanlagt**||||**20 timmar**|**26  timmar**|

Vecka 11 var den sista iterationen i projektet. Nästa vecka ska vi enbart fixa till den sista dokumentationen. Jag jobbade mycket med testning för att se till så att alla krav som vi hunnit med är testade. Slutpresentationen tog en del tid också.

Det var meningen att vi skulle leverera under veckan. Kunden blev dock sjuk så det sköts till avslutsveckan.

# Vecka 12 (Avslutsvecka)

|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Dokumentation|Personlig reflektion|Klar|3 timmar|4 timmar|
|-|Dokumentation|Slutrapport|Klar|4 timmar|4 timmar|
|-|Dokumentation|Färdigställa dokumentation|Klar|2 timme|2 timmar|
|-|Kund|Slutleverans + slutmöte|Ej påbörjad|4 timmar|-|
|**Sammanlagt**||||**20 timmar**|**20 timmar**|

Vi har förgäves försökt få tag på kunden via mail och telefon men när denna rapport färdigställs har hon inte velat prata med oss.

Därför är slutleveransen ej påbörjad. Bristen på slutleverans och ett slutligt acceptanstest leder till att min tidsrapport är någon timme från 180 timmar. Tycker ändå att jag kommit upp i den tiden jag ska ha.
 
Om vi till slut får tag på kunden kan vi göra denna leverans, annars är projektet klart för min och gruppens del.