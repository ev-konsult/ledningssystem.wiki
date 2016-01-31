***Skapad: 28 januari 2016*** <br>
***Uppdaterad: 31 januari 2016***

###Personas

|Prio|Persona|Typ|
|-------|------|----------:|
|Primär|Malin Ekström|Produktionschef|
|Sekundär|Hassan Kadrija|Admin|
|Tertiär|Sven Stenberg|Svetsare|

<br>
##Case 1 - Inloggning
###Use case 1.1: Malin loggar in via stationär dator
1. Systemet visar ett inloggningsformulär
2. a) Malin matar in korrekt användarnamn och lösenord
3. Malin klickar på knappen för att logga in
4. Systemet välkomnar Malin och tar henne till startsidan (dashboard)

**Sekundärt use case: Felhantering** <br>
2. b) Malin matar in inkorrekt användarnamn eller lösenord <br>
3. Malin klickar på knappen för att logga in <br>
4. Systemet meddelar Malin att lösenordet eller användarnamnet är felaktigt <br>

**Tertiärt use case: Cookies**<br>
2. c) Malin matar in korrekt användarnamn och lösenord och klickar i checkboxen "kom ihåg mig"

###Use case 1.2: Malin loggar in via smartphone
*Pre req. Use case 1.1 steg 1, 2 och 3* <br>
4. Systemet välkomnar Malin och frågar henne vad hon vill göra

<br>
##Case 2 - Hantera användare
###Use case 2.1: Lägga till ny användare
*Pre req. Inloggad som admin* <br>

1. Hassan väljer att hantera användare i menyn
2. Systemet visar en lista med alla användare
3. a) Hassan väljer att skapa en ny användare
4. Systemet visar ett formulär för att skapa en ny användare
	- För- och efternamn
	- E-post
	- Befattning (Väljs från lista)
		* Kanske möjligheten att skapa en ny befattning även här?
	- Checklistor för rättigheter i Systemet
	- Lägga till underordnad personal (ger rättigheter till användaren att skapa uppgifter för underordnad)
5. Hassan matar in information om den nya användaren
6. Hassan klickar på knappen för att skapa användaren
7. Systemet genererar ett tillfälligt lösenord automatiskt
8. Systemet skickar ett e-post till användaren
9. Systemet bekräftar för Hassan att användaren är skapad

###Use case 2.2: Visa och uppdatera en befintlig användare
*Pre req. Inloggad som admin* <br>
*Pre req. Use case 2.1 steg 1 och 2* <br>
3. b) Hassan väljer att visa en användare från listan <br>
4. Systemet visar användaren för Hassan <br>
5. Hassan väljer att uppdatera information hos användaren <br>
6. Hassan klickar på knappen för att spara uppdatering <br>
7. Systemet bekräftar för Hassan att användaren är sparad <br>

###Use case 2.3: Ta bort en befintlig användare
*Pre req. Inloggad som admin* <br>
*Pre req. Use case 2.1 steg 1 och 2* <br>
3. c) Hassan klickar på knappen för att ta bort en användare i listan <br>
4. Systemet vill att Hassan bekräftar att han verkligen vill ta bort användaren <br>
5. Hassan bekräftar att han vill ta bort användaren <br>
6. Systemet bekräftar för Hassan att användaren är borttagen <br>

<br>
##Case 3 - Hantera nyheter
###Use case 3.1: Lägga till nyhet
*Pre req. Inloggad med rättighet att hantera nyheter* <br>

1. Malin väljer nyhetshanteraren i menyn
2. Systemet visar alla nyheter i en lista
3. a) Malin väljer att lägga till en nyhet
4. Systemet visar ett formulär för att skapa nyhet
	- Titel på nyhet
	- Brödtext
	- Möjligheten att ladda upp en bild
	- Möjligheten att bifoga dokument (från dokumentsamling)
5. Malin fyller i formuläret korrekt
6. Malin klickar på knappen för att skapa nyhet
7. Systemet bekräftar för Malin att nyheten har skapats

###Use case 3.2: Visa och uppdatera nyhet
*Pre req. Inloggad med rättighet att hantera nyheter* <br>
*Pre req. Use case 3.1 steg 1 och 2* <br>
3. b) Malin väljer att visa en nyhet från listan <br>
4. Systemet visar nyheten för Malin <br>
5. Malin väljer att uppdatera information i nyheten <br>
6. Malin klickar på knappen för att spara uppdateringen <br>
7. Systemet bekräftar för Malin att nyheten är uppdaterad <br>

###Use case 3.3: Ta bort en befintlig nyhet
*Pre req. Inloggad med rättighet att hantera nyheter* <br>
*Pre req. Use case 3.1 steg 1 och 2* <br>
3. c) Malin klickar på knappen för att ta bort en nyhet <br>
4. Systemet vill att Malin bekräftar att hon verkligen vill ta bort nyheten <br>
5. Malin bekräftar att hon vill ta bort nyheten <br>
6. Systemet bekräftar för Malin att nyheten är borttagen <br>

###Use case 3.4: Läsa senaste nyheten från stationär dator
*Pre req. Inloggad från stationär dator* <br>

1. Sven klickar på den första nyheten i listan på "Dashboarden"
2. Gränssnittet expanderar nyheten så att hela nyheten visas (sidrullning vid behov)

###Use case 3.5: Läsa senaste nyheten från smartphone
*Pre req. Inloggad från smartphone* <br>

1. Sven väljer att "gå till intranätet"
2. Systemet tar Sven vidare till "Dashboarden"
3. Sven klickar på den första nyheten i listan på "Dashboarden"
4. Gränssnittet expanderar nyheten så att hela nyheten visas (sidrullning vid behov)

###Use case 3.6: Läsa en gammal nyhet (den 26:e nyheten)
*Pre req. Inloggad och har "Dashboarden" aktiv* <br>

1. Sven väljer att läsa fler nyheter
2. Systemet visar en sida med nyheterna 1-25 för Sven
3. Sven väljer att bläddra till nästa sida med nyheter
4. Systemet visar en ny sida med nyheterna 26-51 för Sven
5. Sven klickar på den 26:e nyheten 
6. Gränsnittet visar nyheten för Sven i en "popup"

<br>
##Case 4 - Hantera verksamhetens mål (statistik)
###Use case 4.1: Lägga till statistik
*Pre req. Inloggad med rättigheter att hantera mål* <br>

1. Malin väljer målhanteraren i menyn
2. Systemet visar alla mål i en lista
3. a) Malin väljer att lägga till ett mål
4. Systemet visar ett formulär för att skapa ett mål
	- Titel på mål
	- Notering (valfri)
	- Val av diagram
		* Mata in statistisk data
	- Möjligheten att bifoga dokument (från dokumentsamling)
5. Malin fyller i formuläret korrekt
6. Malin klickar på knappen för att skapa mål
7. Systemet bekräftar för Malin att målet är skapat

###Use case 4.2: Visa och uppdatera mål
*Pre req. Inloggad med rättigheter att hantera mål* <br>
***Samma förfarande som Use case 3.2***

###Use case 4.3: Ta bort ett befintligt mål
*Pre req. Inloggad med rättigheter att hantera mål* <br>
***Samma förfarande som Use case 3.3***

###Use case 4.4: Läsa senaste målet från stationär dator
*Pre req. Inloggad från stationär dator* <br>
<br>
**Samma förfarande som Use case 3.4**

###Use case 4.5: Läsa senaste målet från smartphone
*Pre req. Inloggad från smartphone* <br>
***Samma förfarande som Use case 3.5***

###Use case 4.6: Läsa ett gammalt mål (det 26:e målet)
*Pre req. Inloggad och har "Dashboarden" aktiv* <br>
***Samma förfarande som Use case 3.6***

<br>
##Case 5 - Hantera uppgifter (Överordnad)
###Use case 5.1: Skapa uppgift till person
*Pre req. Inloggad som överordnad till annan person*<br>
*(Alt) Pre req. Inloggad med ärvda rättigheter från annan överordnad (sekreterare)*<br>

1. Malin väljer att hantera uppgifter i menyn
2. Systemet visar en lista med underordnade personer
3. a) Malin väljer att visa Sven från listan
4. Systemet visar kort information om Sven och hans nuvarande uppgifter
5. Malin väljer att lägga till en ny uppgift till Sven
6. Systemet visar ett formulär för att skapa en uppgift
	- Titel på uppgift
	- Förklarande text
	- Möjligheten att hänvisa till annan person (beställare)
	- Möjlighet att bifoga ett dokument (från dokumentsamlingen)
7. Malin fyller i formuläret korrekt
8. Malin klickar på knappen för att skapa uppgift
9. Systemet ger Malin möjligheten att skriva ett eget noteringsmeddelande till Sven
10. Malin skriver ett noteringsmeddelande och bekräftar att uppgiften är korrekt
11. Systemet skickar en notis till Sven
12. Systemet bekräftar för Malin att uppgiften är skapad och att Sven har blivit informerad

###Use case 5.2: Visa och uppdatera uppgift
*Pre req. Inloggad som överordnad till annan person*<br>
*(Alt) Pre req. Inloggad med ärvda rättigheter från annan överordnad (sekreterare)*<br>
<br>
5. b) Malin väljer att visa redan befintlig uppgift <br>
6. Systemet visar uppgiften för Malin <br>
7. Malin väljer att uppdatera uppgiften <br>
8. Systemet tillåter Malin att ändra i informationen <br>
9. Malin ändrar och klickar på knappen för att uppdatera uppgiften <br>
10. Use case 5.1, steg 9, 10, 11 <br>
12. Systemet bekräftar för Malin att uppgiften är uppdaterad och att Sven har blivit informerad <br>

###Use case 5.3: Ta bort en befintlig uppgift
*Pre req. Inloggad som överordnad till annan person*<br>
*(Alt) Pre req. Inloggad med ärvda rättigheter från annan överordnad (sekreterare)*<br>
<br>
5. c) Malin väljer att ta bort redan befintlig uppgift <br>
6. Systemet ger Malin möjligheten att skriva ett eget noteringsmeddelande till Sven <br>
7. Malin skriver ett noteringsmeddelande och bekräftar borttagningen <br>
8. Systemet skickar en notis till Sven <br>
9. Systemet bekräftar för Malin att uppgiften är borttagen och att Sven blivit informerad <br>

<br>
##Case 6 - Hantera uppgifter (Underordnad)
###Use case 6.1: Påbörja uppgift från stationär dator
*Pre req. Inloggad från stationär dator* <br>

1. Sven klickar på den första uppgiften i listan på "Dashboarden"
2. Gränssnittet expanderar uppgiften så att all information visas (sidrullning vid behov)
3. Sven ändrar enkelt status på uppgiften för att påbörja den
4. Systemet visar tydligt att statusen för uppgiften är "påbörjad"

###Use case 6.2: Påbörja uppgift från smartphone
*Pre req. Inloggad från smartphone* <br>

1. Sven väljer "Mina uppgifter"
2. Systemet tar Sven vidare till sina uppgifter
3. Sven klickar på den första uppgiften i listan
4. *Use case 5.4, steg 2, 3 och 4*


###Use case 6.3: Avsluta uppgift
*Pre req. Inloggad och visar en uppgift* <br>

1. Sven ändrar enkelt status på uppgiften för att avsluta den
2. Systemet frågar Sven om några avvikelser eller förbättringar bör noteras
3. Sven fyller i eventuella avvikelser och förbättringar och bekräftar att uppgiften är klar
4. Systemet visar tydligt att uppgiften är klar och flyttar ner den från listan

<br>
##Case 7 - Hantera dokument

<br>
##Case 8 - Hantera kalender

<br>
##Case 9 - Hantera tidsrapport

<br>
##Case 11 - Hantera profilbild