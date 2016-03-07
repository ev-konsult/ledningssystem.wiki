# Enhetstester

### [Test-rutiner](https://github.com/ev-konsult/ledningssystem/wiki/Testrutin)

## Kontaktpersonsmodellen

- Finns i filen test/models/contact_person_test.rb  
- Körs med "rake test:models"  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 2.11 - Kontaktperson åt användare | ✓ | emailrequired | Testar att kontaktpersoner inte kan skapas utan email |
| 2.11 - Kontaktperson åt användare | ✓ | emailwrongformat | Testar att man inte kan skapa kontaktperson med felformatterad email |
| 2.11 - Kontaktperson åt användare | ✓ | emailrightformat | Testar att man kan skapa kontaktperson med rätt formaterad email |
| 2.11 - Kontaktperson åt användare | ✓ | namerequired | Testar att man inte kan skapa kontaktperson utan namn |
| 2.11 - Kontaktperson åt användare | ✓ | namelength | Testar att man inte kan skapa ett för långt namn för kontaktpersoner |
| 2.11 - Kontaktperson åt användare | ✓ | phonerequired | Testar att man inte kan skapa kontaktperson utan telefon |
| 2.11 - Kontaktperson åt användare| ✓ | phonewrongformat | Testar att man inte kan skapa kontaktperson med fel formaterad telefon |
| 2.11 - Kontaktperson åt användare | ✓ | phonerightformat | Testar att man kan skapa kontaktperson med rätt formaterad telefon |

## Användarmodellen

- Finns i filen test/models/user_test.rb  
- Körs med "rake test:models"  
  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | namerequired | Användare kan inte skapas utan namn |
| 1.1 - Skapa inloggningssystem | ✓ | namelength | Användare kan inte skapas med namn längre än 100 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | duplicatedename | Namn måste vara unika |
| 1.1 - Skapa inloggningssystem | ✓ | minimumpassword | Lösenord måste vara minst 6 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | emailrequired | Emailadress krävs |
| 1.1 - Skapa inloggningssystem | ✓ | email wrong format | Emailadress måste vara på format "foobar@domän.toppdomän" |
| 1.1 - Skapa inloggningssystem | ✓ | email right format | Emailadress kan skapas med rätt format |
| 1.1 - Skapa inloggningssystem | ✓ | ssnrequired | Personnummer krävs |
| 1.1 - Skapa inloggningssystem | ✓ | ssn wrong format | Personnummer måste vara på format "YYMMDD-XXXX" |
| 1.1 - Skapa inloggningssystem | ✓ | ssn right format | Personnummer kan skapas med rätt format |
| 1.1 - Skapa inloggningssystem | ✓ | phonerequired | Telefonnummer krävs |
| 1.1 - Skapa inloggningssystem | ✓ | phone wrong format | Telefonnummer måste formateras som ett telefonnummer |
| 1.1 - Skapa inloggningssystem | ✓ | phone right format | Telefonnummer kan skapas med rätt format |
| 4.1 - Hashade lösenord till användarna | ✓ | should hash password with bcrypt | Lösenord måste hashas med bcrypt |
| 1.3 - Administrationsverktyg | ✓ | search should filter result | Admin kan söka på användares namn |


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
| 1.7 - Nyhets-CMS | ✓ | should not be valid without start-date | Task måste ha ett startdatum |
| 1.7 - Nyhets-CMS | ✓ | should not be valid without title | Task måste ha en titel |
| 1.7 - Nyhets-CMS | ✓ | should not be valid with too short title | Titeln får inte vara kortare än 4 tecken |
| 1.7 - Nyhets-CMS | ✓ | should not be valid with too long title | Titeln får inte vara längre än 255 tecken |
| 1.7 - Nyhets-CMS | ✓ | should not be valid without description | Task måste ha en beskrivning |
| 1.7 - Nyhets-CMS | ✓ | should not be valid with too short description | Beskrivningen får inte vara kortare än 4 tecken |
| 1.7 - Nyhets-CMS | ✓ | should not be valid without end-date | Task måste ha en deadline |
| 1.7 - Nyhets-CMS | ✓ | should not be valid with start-date in the past | Startdatumet måste vara i framtiden |
| 1.7 - Nyhets-CMS | ✓ | should not be valid with end-date before start-date | Deadline får inte vara innan startdatumet |

## Educationcontrollern

- Finns i filen test/models/education_test.rb
- Körs med "rake test:models"

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 2.7 - Nyhets-CMS | ✓ | namerequired | Utbildningen måste ha ett namn |
| 2.7 - Nyhets-CMS | ✓ | namelength | Utbildningens namn får inte vara för långt |
| 2.7 - Nyhets-CMS | ✓ | schoolrequired | Utbildningen måste ha en skola |
| 2.7 - Nyhets-CMS | ✓ | schoollength | Skolans namn får inte vara för långt |

## Användarcontrollern

- Finns i filen test/controllers/users_controller_test.rb  
- Körs med "rake test:controllers"  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | create user | Testar att användare skapas, att redirecten blir rätt, och att flashmeddelandet stämmer |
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

- Finns i filen test/controllers/task_controllers_test.rb  
- Körs med "rake test:controllers" 

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.7 - Uppgifts-CMS | ✓ | index | Testar att uppgifter kan listas |
| 1.7 - Uppgifts-CMS | ✓ | show | Testar att specifik uppgift kan visas |
| 1.7 - Uppgifts-CMS | ✓ | should create task | Testar att uppgift kan skapas |
| 1.7 - Uppgifts-CMS | ✓ | should edit task | Testar att specifik uppgift kan editeras |
| 1.7 - Uppgifts-CMS | ✓ | should not add duplicate users to task | Testar att en användare inte kan få en task 2 gånger |

# Integrationstester

##### admin_article_test

- Krav: 1.3 - Administrationsverktyg, 1.4 - Nyhets-CMS
- Finns i: test/integration/admin_article_test.rb  
- Testmetod: "admin logs in adds article edits it and deletes it"
- Sekvens: Admin loggar in -> skapar en artikel -> ändrar artikeln -> tar bort artikeln -> loggar ut
- Status: :ok:

##### admin_search_user_test

- Krav: 1.3 - Administrationsverktyg
- Finns i: test/integration/admin_search_user_test.rb  
- Testmetod: "admin searches for a user"
- Sekvens: Admin loggar in -> söker på användare som finns -> söker på användare som inte finns
- Status: :ok:

##### admin_assigns_task_test

- Krav: 1.7 - Uppgifts-CMS, 1.8 - Ge uppgifter
- Finns i: test/integration/admin_assigns_task_test.rb  
- Testmetod: "admin creates task, assigns users to it and marks it as complete"
- Sekvens: Admin loggar in -> skapar en uppgift -> ändrar vilka användare som är kopplade till uppgiften -> markerar uppgiften som klar
- Status: :ok:

# Manuella tester

## XSS-test

##### Krav

4.4 - XSS-säkert

##### Bakgrund

XSS-attacker innebär att en användare injicerar JavaScript i applikationen, genom att utnyttja användarinput som inte filtreras på HTML-taggar. När användarens input skrivs ut på sidan så exekveras den inskrivna JavaScript-koden. Detta kan attackeraren utnyttja för att exempelvis komma åt känslig information.

##### Genomförande 

Denna kodsnutt kommer att skickas in i olika formulär i applikationen:

`<script>alert("hacked!");</script>`

Om något formulär är öppet för XSS-attacker kommer koden mellan script-taggarna att exekveras. Dessa formulär testas:

- sessions/new
- AJAX-formulär för att lägga till utbildning (finns i users/show)
- users/new
- users/edit
- articles/new
- articles/edit
- tasks/new
- tasks/edit

##### Resultat

Alla formulär har testats. Resultatet blir att taggarna skrivs ut i bokstavlig form istället för att exekveras av JavaScript-tolken. Kravet är därför uppfyllt.