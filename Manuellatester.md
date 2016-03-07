# Manuella tester

### [Test-rutiner](https://github.com/ev-konsult/ledningssystem/wiki/Testrutin)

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

##### 2016-03-05