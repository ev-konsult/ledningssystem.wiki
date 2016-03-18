# Enhetstester 

Enhetstester testas vid varje push till github.

### [Test-rutiner](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation-och-testrutin)

## Kontaktpersonsmodellen

- Finns i filen test/models/contact_person_test.rb  
- Körs med "rake test:models"  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 2.11 - Kontaktperson åt användare | ✓ | emailnotrequired | Testar att kontaktpersoner kan skapas utan email |
| 2.11 - Kontaktperson åt användare | ✓ | emailwrongformat | Testar att man inte kan skapa kontaktperson med felformatterad email |
| 2.11 - Kontaktperson åt användare | ✓ | emailrightformat | Testar att man kan skapa kontaktperson med rätt formaterad email |
| 2.11 - Kontaktperson åt användare | ✓ | namenotrequired | Testar att man kan skapa kontaktperson utan namn |
| 2.11 - Kontaktperson åt användare | ✓ | namelength | Testar att man inte kan skapa ett för långt namn för kontaktpersoner |
| 2.11 - Kontaktperson åt användare | ✓ | phonenotrequired | Testar att man kan skapa kontaktperson utan telefon |
| 2.11 - Kontaktperson åt användare| ✓ | phonewrongformat | Testar att man inte kan skapa kontaktperson med fel formaterad telefon |
| 2.11 - Kontaktperson åt användare | ✓ | phonerightformat | Testar att man kan skapa kontaktperson med rätt formaterad telefon |

## Användarmodellen

- Finns i filen test/models/user_test.rb  
- Körs med "rake test:models"  
  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | usernamerequired | Användare kan inte skapas utan användarnamn |
| 1.1 - Skapa inloggningssystem | ✓ | firstnamenotrequired | Användare kan skapas utan förnamn |
| 1.1 - Skapa inloggningssystem | ✓ | lastnamenotrequired | Användare kan skapas utan efternamn |
| 1.1 - Skapa inloggningssystem | ✓ | usernamelength | Användare kan inte skapas med användarnnamn längre än 100 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | usernametooshort | Användare kan inte skapas med användarnnamn kortare än 3 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | firstnamelength | Användare kan inte skapas med förnamn längre än 100 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | firstnametooshort | Användare kan inte skapas med förnamn kortare än 3 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | lastnamelength | Användare kan inte skapas med efternamn längre än 100 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | lastnametooshort | Användare kan inte skapas med efternamn kortare än 3 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | duplicatedename | Namn måste vara unika |
| 1.1 - Skapa inloggningssystem | ✓ | minimumpassword | Lösenord måste vara minst 6 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | emailnotrequired | Emailadress krävs ej |
| 1.1 - Skapa inloggningssystem | ✓ | email wrong format | Emailadress måste vara på format "foobar@domän.toppdomän" |
| 1.1 - Skapa inloggningssystem | ✓ | email right format | Emailadress kan skapas med rätt format |
| 1.1 - Skapa inloggningssystem | ✓ | ssnnotrequired | Personnummer krävs ej |
| 1.1 - Skapa inloggningssystem | ✓ | ssn wrong format | Personnummer måste vara på format "YYMMDD-XXXX" |
| 1.1 - Skapa inloggningssystem | ✓ | ssn right format | Personnummer kan skapas med rätt format |
| 1.1 - Skapa inloggningssystem | ✓ | phonenotrequired | Telefonnummer krävs ej|
| 1.1 - Skapa inloggningssystem | ✓ | phone wrong format | Telefonnummer måste formateras som ett telefonnummer |
| 1.1 - Skapa inloggningssystem | ✓ | phone right format | Telefonnummer kan skapas med rätt format |
| 1.1 - Skapa inloggningssystem | ✓ | minimum password | Lösenord måste vara mins 5 tecken|
| 1.1 - Skapa inloggningssystem | ✓ | password too long | Lösenord kan inte vara längre än 100 tecken|
| 1.1 - Skapa inloggningssystem | ✓ | password must match password confirmation | Lösenord måste vara samma som bekräfta lösenord|
| 1.1 - Skapa inloggningssystem | ✓ | valid password matching password confirmation makes user valid | Ett lösenord med rätt längd som matchar bekräfta lösenord är giltigt|
| 4.1 - Hashade lösenord till användarna | ✓ | should hash password with bcrypt | Lösenord måste hashas med bcrypt |
| 1.3 - Administrationsverktyg | ✓ | search should filter result | Admin kan söka på användares namn |
| 1.3 - Administrationsverktyg | ✓ | sorting users | Admin kan sortera användare efter olika kriterium |
| 1.9 - Befattningar/roller i systemet | ✓ | user role methods | Användare får rätt roller |


## Artikelmodellen

- Finns i filen test/models/article_test.rb
- Körs med "rake test:models"

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.4 - Nyhets-CMS | ✓ | create article without title, should not be valid | Artiklar kan inte skapas utan titel |
| 1.4 - Nyhets-CMS | ✓ | create article without body, should not be valid | Artiklar kan inte skapas utan innehåll |
| 1.4 - Nyhets-CMS | ✓ | create a valid article | Artiklar kan skapas |
| 1.4 - Nyhets-CMS | ✓ | create an article with to long title | Artiklar med 256 tecken långa titlar kan inte skapas |
| 1.4 - Nyhets-CMS | ✓ | create an article with to short title | Artiklar med titlar under 10 tecken kan inte skapas |
| 1.4 - Nyhets-CMS | ✓ | create an article with to short body | Artiklar med innehåll under 10 tecken kan inte skapas |

## Taskmodellen

- Finns i filen test/models/task_test.rb
- Körs med "rake test:models"

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.7 - Uppgifts-cms | ✓ | should not be valid without title | Task måste ha en titel |
| 1.7 - Uppgifts-cms | ✓ | should not be valid with too short title | Titeln får inte vara kortare än 4 tecken |
| 1.7 - Uppgifts-cms | ✓ | should not be valid with too long title | Titeln får inte vara längre än 255 tecken |
| 1.7 - Uppgifts-cms | ✓ | should not be valid without description | Task måste ha en beskrivning |
| 1.7 - Uppgifts-cms | ✓ | should not be valid with too short description | Beskrivningen får inte vara kortare än 4 tecken |
| 1.7 - Uppgifts-cms | ✓ | should not be valid without end-date | Task måste ha en deadline |
| 1.7 - Uppgifts-cms | ✓ | should not be valid with start-date in the past | Startdatumet måste vara i framtiden |
| 1.7 - Uppgifts-cms | ✓ | should not be valid with end-date before start-date | Deadline får inte vara innan startdatumet |
| 1.7 - Uppgifts-cms | ✓ | should not be valid with invalid date for start | Startdatum får inte vara felformaterat |
| 1.7 - Uppgifts-cms | ✓ | should not be valid with invalid date for end | Deadline får inte vara felformaterat |

## Educationcontrollern

- Finns i filen test/models/education_test.rb
- Körs med "rake test:models"

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 2.7 - Användare har utbildning tillagd | ✓ | namerequired | Utbildningen måste ha ett namn |
| 2.7 - Användare har utbildning tillagd | ✓ | namelength | Utbildningens namn får inte vara för långt |
| 2.7 - Användare har utbildning tillagd | ✓ | schoolrequired | Utbildningen måste ha en skola |
| 2.7 - Användare har utbildning tillagd | ✓ | schoollength | Skolans namn får inte vara för långt |

## Användarcontrollern

- Finns i filen test/controllers/users_controller_test.rb  
- Körs med "rake test:controllers"  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | create user | Testar att användare skapas, att redirecten blir rätt, och att flashmeddelandet stämmer |
|  1.9 - Befattningar/roller i systemet, 5.1 - 	Roller har skriv möjligheter | ✓ | user get different rights | Testar att användare med olika roller har olika rättigheter till resurser|
| 1.1 - Skapa inloggningssystem | ✓ | non admins should not be able to create users | Testar att ickeadmins inte kan skapa användare |
| 1.3 - Administrationsverktyg | ✓ | destroy user | Testar att admins kan ta bort användare |
| 1.3 - Administrationsverktyg | ✓ | non admins should not be able to destroy users | Testar att ickeadmins inte kan ta bort användare |
| 1.3 - Administrationsverktyg | ✓ | admin page should list users | Testar att användare listas i administrationsgränssnittet |

## Sessionscontrollern

- Finns i filen test/controllers/sessions_controllers_test.rb  
- Körs med "rake test:controllers"  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | should successfully log in | Testar att användaren är inloggad efter inloggningsförsök med rätt uppgifter |
| 1.1 - Skapa inloggningssystem | ✓ | should not log in with wrong password | Testar att användaren inte loggas in med fel lösenord |
| 2.1 - Kom ihåg-funktion | ✓ | log in with remember me | Testar att inloggad användare sparas i en cookie om man klickar i "kom ihåg mig" |
| 2.1 - Kom ihåg-funktion | ✓ | log in without remember me | Testar att inloggad användare inte sparas i en cookie om man inte klickar i "kom ihåg mig" |

## Taskcontrollern

- Finns i filen test/controllers/tasks_controllers_test.rb  
- Körs med "rake test:controllers" 

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.7 - Uppgifts-CMS | ✓ | index | Testar att uppgifter kan listas |
| 1.7 - Uppgifts-CMS | ✓ | show | Testar att specifik uppgift kan visas |
| 1.7 - Uppgifts-CMS | ✓ | should create task | Testar att uppgift kan skapas |
| 1.7 - Uppgifts-CMS | ✓ | should edit task | Testar att specifik uppgift kan editeras |
| 1.7 - Uppgifts-CMS | ✓ | should not add duplicate users to task | Testar att en användare inte kan få en task 2 gånger |

## Artikelcontrollern

- Finns i filen test/controllers/articles_controllers_test.rb  
- Körs med "rake test:controllers" 

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.4 - Nyhets-cms | ✓ | index | Testar att nyheter kan listas |
| 1.4 - Nyhets-cms | ✓ | search index | Testar att nyheter kan listas med korrekt sökning |
| 1.4 - Nyhets-cms | ✓ | make sure valid article is saved | Testar att giltig nyhet kan skapas |
| 1.4 - Nyhets-cms | ✓ | successful edit | Testar att giltig ändring av nyhet genomförs |
| 1.4 - Nyhets-cms | ✓ | unsuccessful edit | Testar att ogiltig ändring av nyhet inte genomförs |
| 1.4 - Nyhets-cms | ✓ | make sure invalid article is not saved | Testar att ogiltig nyhet inte sparas |
| 1.4 - Nyhets-cms | ✓ | make sure article is destroyed | Testar att nyhet kan tas bort |

## Statistikcontrollern

- Finns i filen test/controllers/statistics_controllers_test.rb  
- Körs med "rake test:controllers" 

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.5 - Statistik-cms | ✓ | show statistics | Testar att statistik kan hämtas och visas i DIV-element |