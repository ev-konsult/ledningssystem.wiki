# Enhetstester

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
| 3.1 - Hashade lösenord till användarna | ✓ | should hash password with bcrypt | Lösenord måste hashas med bcrypt |
| 1.4 - Administrationsgränssnitt | ✓ | search should filter result | Admin kan söka på användares namn |


## Artikelmodellen

- Finns i filen test/models/article_test.rb
- Körs med "rake test:models"

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.5 - Nyhets-CMS | ✓ | create article without title, should not be valid | Artiklar kan inte skapas utan titel |
| 1.5 - Nyhets-CMS | ✓ | create article without body, should not be valid | Artiklar kan inte skapas utan innehåll |
| 1.5 - Nyhets-CMS | ✓ | create a valid article | Artiklar kan skapas |
| 1.5 - Nyhets-CMS | ✓ | create an article with to long title | Artiklar med 256 tecken långa titlar kan inte skapas |
| 1.5 - Nyhets-CMS | ✓ | create an article with to short title | Artiklar med titlar under 10 tecken kan inte skapas |
| 1.5 - Nyhets-CMS | ✓ | create an article with to short body | Artiklar med innehåll under 10 tecken kan inte skapas |

## Artikelcontrollern

- Finns i filen test/controllers/articles_controller_test.rb
- Körs med "rake test:controllers"

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.5 - Nyhets-CMS | ✓ | make sure valid article is saved | Artiklar kan skapas och sparas |
| 1.5 - Nyhets-CMS | ✓ | make sure invalid article is not saved | Felhantering vid "dålig" artikel |
| 1.5 - Nyhets-CMS | ✓ | make sure article is destroyed | Artiklar kan tas bort |
| 1.5 - Nyhets-CMS | ✓ | successful edit | Integrationstest av scenario för framgångsrik ändring av artiklar |
| 1.5 - Nyhets-CMS | ✓ | unsuccessful edit | Integrationstest av scenario för icke framgångsrik ändring av artiklar |

## Användarcontrollern

- Finns i filen test/controllers/users_controller_test.rb  
- Körs med "rake test:controllers"  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | create user | Testar att användare skapas, att redirecten blir rätt, och att flashmeddelandet stämmer |
| 1.1 - Skapa inloggningssystem | ✓ | non admins should not be able to create users | Testar att ickeadmins inte kan skapa användare |
| 1.4 - Administrationsgränssnitt | ✓ | destroy user | Testar att admins kan ta bort användare |
| 1.4 - Administrationsgränssnitt | ✓ | non admins should not be able to destroy users | Testar att ickeadmins inte kan ta bort användare |
| 1.4 - Administrationsgränssnitt | ✓ | admin page should list users | Testar att användare listas i administrationsgränssnittet |

## Sessionscontrollern

- Finns i filen test/controllers/sessions_controllers_test.rb  
- Körs med "rake test:controllers"  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | should successfully log in | Testar att användaren är inloggad efter inloggningsförsök med rätt uppgifter |
| 1.1 - Skapa inloggningssystem | ✓ | non admins should not be able to create users | Testar att användare inte är inloggade efter inloggningsförsök med fel uppgifter |
| 1.3 - Kom ihåg-funktion | ✓ | log in with remember me | Testar att inloggad användare sparas i en cookie om man klickar i "kom ihåg mig" |
| 1.3 - Kom ihåg-funktion | ✓ | log in without remember me | Testar att inloggad användare inte sparas i en cookie om man inte klickar i "kom ihåg mig" |

# Integrationstester

Bla bla bla

# Användartester

Bla bla bla