##Top 5
|Risk|Krav|Riskfaktor|Påverkan|Åtgärd|Ansvarig|Status|Datum|
|---|----|----|----|---|---|---|----|
|Gems|Alla tredje-parts-krav, problem inom gruppen|5|3|Inte förlita oss på Gems(mer info nedan...)|Tekniska ansvariga|Kontinuerlig|2016-02-02|
|Komplexitet|Alla|3|5|En funktionalitet i taget|Scrum-master|Kontinuerlig|2016-02-02|
|Kunden|Alla|6|6|Hålla kontakten|Kundansvariga|Kontinuerlig|2016-02-02|
|Grupp dynamiken|Alla|3|5|Gruppmöte -> handledare -> kursansvarig|Alla|Kontinuerlig|2016-01-28|
|Kopplingen mellan font och back|Alla|3|5|Många små möten, Use casen|Scrum-master|Kontinuerlig|2016-01-28|

Gruppen fungerar bra tillsammans men det förekommer ofta konflikter när front-end och back-end har olika idéer om systemets arkitektur.

Gems Vi har med gems som en av våra topp risker på grund av att eftersom vi använder oss av olika gems i projektet så finns det alltid en chans att det dessa skapar problem. Det kan vara allt från att de måste hållas uppdaterade och gör man ej detta så kan stora delar av vår applikation krascha. Åtgärden för detta är att vi inte till 100 % litar på våra gems utan dubbel kollar ofta så att alla är uppdaterade och fungerar som de ska.

I [Mjukvaruarktekturen](https://github.com/ev-konsult/ledningssystem/wiki/Mjukvaruarkitektur) kan du se de gem som vi själva har lagt till för användning i vår applikation.
  
##Riskspecifikation
|Risk|Krav|Riskfaktor|Påverkan|Åtgärd|Ansvarig|Status|Datum|
|---|----|----|----|---|---|---|----|
|Kunden|Alla|6|6|Hålla kontakten|Kundansvariga|Kontinuerlig|2016-01-28|
|Implementering av roller|Alla|eliminerat|eliminerat|Påbörja implementering så fort som möjligt|Alla|Kontinuerlig|2016-02-08|
|Komplexitet|Alla|3|5|En funktionalitet i taget|Scrum-master|Kontinuerlig|2016-01-28|
|Tiden|Alla|3|5|En funktionalitet i taget|Scrum-master|Kontinuerlig|2016-01-28|
|Gems|Alla tredje-parts-krav, problem inom gruppen|5|3|Inte förlita oss på Gems|Tekniska ansvariga|Kontinuerlig|2016-01-28|
|Publicering (Heroku)|Publiceringen|3|7|Ha andra alternativ|Tekniska ansvariga|Kontinuerlig|2016-01-28|
|Versionshantering|Publicering av kod på github||eliminerat|Alla följer samma arbetsflöde|Alla|Kontinuerlig|2016-01-28|
|Travis CI integration med repositoriet|Tester|eliminerat|eliminerat|Lösa integration av Travis CI för automatiska tester på pull request|Testansvarig|Eliminerad|2016-02-01|