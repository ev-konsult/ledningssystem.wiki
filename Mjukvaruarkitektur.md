#Mjukvaruarkitektur 

När kunden beskrev applikationen och dess baskrav för oss, visade det sig att applikationen som hon ville ta fram är uppdelad i olika delar för ett skräddarsytt system som hanterar specifika områden. Exempelvis en del som hanterar nyhetsinlägg, en del som hanterar statistik, och en del som hanterar uppgifter som ska färdigställas av de anställda.
  
Detta blev en drivande faktor i beslutet av teknik och arkitektur för applikationen. Vi valde ramverket Ruby on Rails, på grund av att det ramverket använder en Model-View-Controller arkitektur som passar bra för att arbeta med denna typ av grundkrav.
 
Varje del i systemet kan hanteras av en "resurs" som har en dedikerad modell, controller, testsvit och samling av vyer. Detta gör det väldigt smidigt för oss att arbeta med en sak i taget, exempelvis en funktionalitet per iteration. 

För att lägga till en funktionalitet följer man dessa stegen:
```bash
   $ rails g model model_name
   $ rails g controller controller_name
   $ rake db:migrate
```
I routes.rb skriver man
```ruby
   resources :model_name #I plural
```
Efter detta är det bara att lägga till funktionalitet i controllern, validering i modellen och skapa vyerna man behöver.
  
Rails MVC-struktur gör det också lättare för oss att hålla isär ansvarsområden. Vyerna är till exempel separerade från controllers och modeller, och personerna som jobbar med dem behöver därför inte oroa sig över att förstöra något som andra gruppmedlemmar arbetar på.
  
En ytterligare fördel är testning av applikationen. Det är lätt att skriva och köra tester för specifika områden av applikationen när man har en bra MVC-struktur. Vi kom snabbt in i en rutin där vi testar kod som vi producerar.

  
Databasmodell
![Databasemodel](https://raw.githubusercontent.com/ev-konsult/ledningssystem/master/documentation/databasmodell.png)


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