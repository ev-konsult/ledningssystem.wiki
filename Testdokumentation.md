# Enhetstester

## Användarmodellen

Dessa tester finns i filen app/test/models/user_test.rb  
Körs med "rake test:models"  
  

| Krav | Resultat | Metodnamn | Testar |
|----|-------|---------|-----|
| 1.1 - Skapa inloggningssystem | ✓ | namerequired | Användare kan inte skapas utan namn |
| 1.1 - Skapa inloggningssystem | ✓ | namelength | Användare kan inte skapas med namn längre än 100 tecken |
| 1.1 - Skapa inloggningssystem | ✓ | duplicatedename | Namn måste vara unika |
| 1.1 - Skapa inloggningssystem | ✓ | minimumpassword | Lösenord måste vara minst 6 tecken |

# Integrationstester

Bla bla bla

# Användartester

Bla bla bla