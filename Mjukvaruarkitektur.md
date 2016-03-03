#Mjukvaruarkitektur 

När kunden beskrev applikationen och dess baskrav för oss, visade det sig att applikationen som hon ville ta fram är uppdelad i olika "moduler" som hanterar specifika områden. Exempelvis en modul som hanterar nyhetsinlägg, en modul som hanterar statistik, och en modul som hanterar uppgifter som ska färdigställas av dem anställda.
  
Detta blev en drivande faktor i beslutet av teknik och arkitektur för applikationen. Vi valde ramverket Ruby on Rails, på grund av att det ramverket använder en Model-View-Controller arkitektur som passar bra för att arbeta med denna typ av grundkrav.
 
Varje modul kan hanteras av en "resurs" som har en dedikerad modell, controller, testsvit och samling av vyer. Detta gör det väldigt smidigt för oss att arbeta med en sak i taget, exempelvis en funktionalitet/modul per iteration. 
  
Rails MVC-struktur gör det också lättare för oss att hålla isär ansvarsområden. Vyerna är till exempel separerade från controllers och modeller, och personerna som jobbar med dem behöver därför inte oroa sig över att förstöra något som andra gruppmedlemmar arbetar på.
  
En ytterligare fördel är testning av applikationen. Det är lätt att skriva och köra tester för specifika områden av applikationen när man har en bra MVC-struktur. Vi kom snabbt in i en rutin där vi testar kod som vi producerar.

*Gems
Vi har med gems som en av våra topp risker på grund av att eftersom vi använder oss av olika gems i projektet så finns det alltid en chans att det dessa skapar problem. Det kan vara allt från att de måste hållas uppdaterade och gör man ej detta så kan stora delar av vår applikation krascha. Åtgärden för detta är att vi inte till 100 % litar på våra gems utan dubbel kollar ofta så att alla är uppdaterade och fungerar som de ska. 

*Nedan kan du se de gem som vi själva har lagt till för användning i vår applikation.
  
Databasmodell
![Databasemodel](https://github.com/ev-konsult/ledningssystem/blob/master/databasmodell.png)


Här är en bild som visar hur arkitekturen ser ut i Ruby on Rails:
  
![Rails MVC](http://adrianmejia.com/images/rails_arch.png)

*Gems som vi använder oss av i vårt projekt.

| Gem  | Namn  | Användning  | GitHub  |
| ---- |:-------------:| -----:|-----:|-----:|
| gem  |'bootstrap-sass', '~> 3.3.6'| HTML/CSS/JS-ramverk för frontend | https://github.com/twbs/bootstrap-sass | 
| gem  |'faker', '1.6.1'| Random "fake" användare i databasen| https://github.com/stympy/faker |
| gem  |'tinymce-rails'| Texteditor | https://github.com/spohlenz/tinymce-rails |
| gem  |'puma',           '2.11.1'| Server |https://github.com/puma/puma | 
| gem  |'simple_calendar', "~> 2.0"| Server |https://github.com/excid3/simple_calendar|
| gem  |'paperclip', "~> 4.3"| bild och pdf uppladdning|https://github.com/thoughtbot/paperclip| 