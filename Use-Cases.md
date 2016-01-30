***Skapad: 28 januari 2016*** <br>
***Uppdaterad: 30 januari 2016***

###Personas

|Prio|Persona|Typ|
|-------|------|----------:|
|Primär|Malin Ekström|Produktionschef|
|Sekundär|Hassan Kadrija|Admin|
|Tertiär|Sven Stenberg|Svetsare|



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




##**Case 5. Användaren vill se företagets nyheter**

##**Case 6. Användaren vill se statistiken för företaget**

##**Case 7. Behöriga-användaren lägger till en uppgift till en annan användare**

##**Case 8. Användare skriver ett dokument**

##**Case 9. Användare kollar sin kalender**

##**Case 10. Användaren vill tidsrapportera**

##**Case 11. Användaren lägger upp en profilbild**

##**Case 1: Rapportera tid**

* Bla bla
* bla bla

**Case 2: Lägga till en profilbild**

* Bla bla

**Case 3: Kolla vad som ska göras**

* bla bla

###Administratör

**Case 1: Hantera användare**

* Skapa
* Visa
* Editera
* Ta bort

**Case 2: Hantera tasks**

* Skapa