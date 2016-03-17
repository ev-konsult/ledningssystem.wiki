# Integrationstester

### [Test-rutiner](https://github.com/ev-konsult/ledningssystem/wiki/Testrutin)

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

##### user_privileges_test

- Krav: 1.9 - Befattningar/roller i systemet
- Finns i: test/integration/user_privileges_test.rb  
- Testmetoder: "user privileges", "article privileges", "task privileges"   
- Sekvens: Användare utan tillgång till en resurs loggar in -> försöker komma åt resursen -> blir omdirigerad till sitt konto. Admin och användare med tillgång till en rerurs loggar in -> försöker komma åt resursen -> blir omdirigerad till korrekt vy. Detta upprepas för alla tre resurser i respektive testmetod.
- Status: :ok:

##### admin_and_users_have_different_sidebars_test

- Krav: 1.3 - Administrations verktyg
- Finns i: test/integration/admin_and_users_have_different_sidebars_test.rb
- Testmetod: "admin sidebar should be different from user sidebar"
- Sekvens: Admin loggar in -> det säkerställs att admins sidebar har rätt knappar -> användare loggar in -> det säkerställs att användarens sidebar har rätt knappar
- Status: :ok: