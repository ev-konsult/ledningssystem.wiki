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

## CSRF-test

##### Krav

4.3 - CSRF-säkert

##### Bakgrund

Vid en CSRF-attack görs en otillåten request mot en applikation. Attackeraren utnyttjar att applikationen inte kontrollerar att requests kommer från den faktiska användaren, och kan därför exempelvis otillåtet posta saker via en användares konto.

Det rekommenderade sättet att skydda sig mot detta är med hjälp av en [CSRF-token](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)_Prevention_Cheat_Sheet#General_Recommendation:_Synchronizer_Token_Pattern). Ruby on Rails genererar och verifierar automatiskt detta. Det här testet säkerställer att det sker.

##### Genomförande 

Jag kommer använda [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop) för att skkicka denna POST-request mot https://intraev.herokuapp.com/articles.

`{"article": {"title": "jag är en hacker", "body": "hacking away, hacky hacky hack im so evil"}}`

Detta är en giltig request, bortsett från att det saknas en CSRF-token. Applikationen bör alltså inte acceptera detta.

##### Resultat

Detta får jag som svar från servern:

![http://i.imgur.com/04LcKDD.png](http://i.imgur.com/04LcKDD.png)

"The change you wanted was rejected". Kravet anses därför vara uppfyllt.

##### 2016-03-16