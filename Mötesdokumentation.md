##Kundmöte: Inception, Iteration 2
***5 februari 2016***

***Nästa kundmöte: Torsdagen den 18:e februari klockan 16:00***

**Summering**

Eva var nöjd med det arbete vi gjort hittills och vi verkade vara på rätt väg. Vi fick vissa frågetecken förklarade för oss, bland annat vad gäller statistiken och användarnas information. Det lades även till nya prioriteringar för systemet i form av händelserapportering.


**Diskussion om användare**

Vi diskuterade en hel del om användarna och framför allt vilken information som behövdes.
Följande information kom från Eva:
* Personnummer (ej synligt för alla)
* Adress
* Telefon
* E-post
* Närmast anhörig och kontaktuppgifter till denne (ej synligt för alla?)
* Utbildning och kompetens (ej synligt för alla?)
* Utbildning som behövs (ej synligt för alla)
* Återkommande utbildning - med någon form av tidspann (ej synligt för alla?)

Det bör även finnas en lista på alla användare som alla kan komma åt. 
Notering: Det är smart om vi utformar detta på ett sätt som senare kan användas till en framtida modul för att skicka meddelanden mellan användare.


**Diskussion om Lagar & regler**

Vi diskuterade lite om sidan Lagar & regler och vad som borde finnas där.
Följande information kom från Eva:

* så här ser lagen ut
* så här lever företaget upp till lagen
* kontrollerande information om hur företaget lever upp till lagen


**Diskussion om avvikelser**

Exempel på avvikelser nämndes för området arbetsmiljö där det var viktigt att kunna rapportera avvikelser i form av:

* tillbud som uppstår
* personskador
* olyckor
* avvikelser från arbetsprocessen, exempelvis giftigt ämne som spillts ut


**Diskussion om statisik**

Statistiken är tänkt att visa olika mål eller processer inom olika tidspann (ex. 1 - 5 år)
Man skapar den från grunden genom att exempelvis ange:

* Titel
* Kategori (exempelvis ekonomiska mål, miljömål, arbetsmiljömål etc).
* Typ av diagram
* Enheter och värden
* Antal ”staplar”
* Värde för varje ”stapel”


**Ny funktionalitet**

Händelserapportering (hög prio)
* Användare rapporterar händelser
* Användare med rätt befattning sköter rapporteringen och tilldelar händelsen;
 - Åtgärd
 - Ansvar
 - När det ska vara klart

Tävling 
* Tävlingar med bilder

**Konkurrerande system**

M-files (dokumenthantering)


***


##Kundmöte: Kickoff
***26 januari 2016***

**Beställning**

Uppdraget är att ta fram en webbaserad prototyp av att ledningssystem som skall fungera som ett intranät.  Ledningssystemet skall vara anpassat för små och medelstora företag med upp till 199 användare. Systemet skall både vara anpassningsbart och fungera generellt för flera olika verksamheter. Prototypen skall användas av kund för att presentera en lösning för hur ett ledningssystem i praktiken skulle kunna fungera.


**Bakgrund**

* Underlätta hanteringen av pärmar och papper.
* Få användaren att förstå verksamheten.
* Modernisera verksamheten.


**Användning**

* Systemet skall bistå med relevant information till olika roller inom verksamheten. 
* Systemet skall användas inom olika miljöer, tex inne på en smutsig verkstad, i en taxibil eller i en kontorsmiljö.


**Systemspecifikation (Prioritetsordning)**

1. Nyhetsflöde med bilder (en person ansvarar för uppdatering)
2. Statistik och målsättningar ”Hur går det?”, tex. kvalitetsmål, nöjda kunder, miljöcertifikat med mera
(1-3 personer ansvarar för uppdatering)
3. ”Att göra”  Moduler (uppgifter) till respektive roll (tex. chaufför, admin, miljövårdstekniker)
	Moduler - Mål, förbättringar, avvikelser, tidsredovisning
4. Dokumenthantering (styrande, dokumenterande och redovisande dokument med mera)
5. (Låg prio) Företagets processer (flödesschemat)

**Specifika krav**
* Responsive design (mobile first)
* Roller skapas av admin
* Roller kopplade till inloggning
* Alla inloggade skall komma åt alla roller, oavsett roll. Dock skall bara respektive roll komma åt respektive information? Uppfattade jag det rätt?
* Den som skriver informationen under respektive roll skall kunna peka informationen till en ansvarig.
* Profilen skall gå att personifiera med bild
* Användaren skall även kunna skriva egna inlägg (vart då?)
* Det skall inte gå att kommentera andras inlägg
* Systemet skall kunna vidareutvecklas med ytterligare funktionalitet
* Användaren skall vara beroende av systemet (återkommande användning)