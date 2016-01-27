# Enhetstester

## Användarmodellen

- Finns i filen app/test/models/user_test.rb  
- Körs med "rake test:models"  
  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | namerequired | Användare kan inte skapas utan namn |
| 1.1 - Skapa inloggningssystem | ✓ | namelength | Användare kan inte skapas med namn längre än 100 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | duplicatedename | Namn måste vara unika |
| 1.1 - Skapa inloggningssystem | ✓ | minimumpassword | Lösenord måste vara minst 6 tecken |
| 3.1 - Hashade lösenord till användarna | ✓ | should hash password with bcrypt | Lösenord måste hashas med bcrypt |

## Användarcontrollern

- Finns i filen app/test/controllers/users_controllers_test.rb  
- Körs med "rake test:controllers"  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | create user | Testar att användare skapas, att redirecten blir rätt, och att flashmeddelandet stämmer |
| 1.1 - Skapa inloggningssystem | ✓ | non admins should not be able to create users | Testar att ickeadmins inte kan skapa användare |

## Sessionscontrollern

- Finns i filen app/test/controllers/sessions_controllers_test.rb  
- Körs med "rake test:controllers"  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | should successfully log in | Testar att användaren är inloggad efter inloggningsförsök med rätt uppgifter |
| 1.1 - Skapa inloggningssystem | ✓ | non admins should not be able to create users | Testar att användare inte är inloggade efter inloggningsförsök med fel uppgifter |

# Integrationstester

Bla bla bla

# Användartester

Bla bla bla