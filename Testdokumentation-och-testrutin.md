# Testdokumentation

* [Manuellatester](https://github.com/ev-konsult/ledningssystem/wiki/Manuellatester)
* [Enhetstester](https://github.com/ev-konsult/ledningssystem/wiki/Enhetstester)
* [Integrationstester](https://github.com/ev-konsult/ledningssystem/wiki/Integrationstester)
* [Användartester](https://github.com/ev-konsult/ledningssystem/wiki/Användartester)  

# Testrutiner

## Hur man kör testerna
För att köra alla tester
```shell
  rake test
```
För att köra tester för en enskild del av arkitekturen, t.ex. enbart controllers
```shell
  rake test:controllers # testar alla controllers
  rake test:models      # testar alla models
```

## Testrutin för ledningssystemet
Stor vikt läggs på enhetstester i projektet för att kunna säkerställa kraven. Genom att ha enhetstester för varje model och controller-klass så ser vi vad som har gått sönder i kodbasen vid ändring av kod.

### Automatiska enhetstester
Repositoriet har integrerats med Travis CI för automatiserade tester vid varje merge mot master-branchen. På så sätt är utvecklarna säkra på att det som tidigare fungerat inte förstörs. Detta är applikationens "build-process" som säkerställer att kraven är uppnådda. Inga pull-requests bör mergas med master innan Travis har kört alla tester och ger grönt ljus.

Detta innebär att testerna körs kontinuerligt. Vid varje mergad pull-request (som kan följas via våra commits) har hela vår testsvit körts. Därför står inga specifika datum på de automatiska testerna, då dessa har körts de flesta dagar under projektets gång.

### Manuella tester
Tester körs alltid efter ny funktionalitet har lagts till och tester har skrivits. Om ändringar sker i redan befintlig kod körs tester också för att säkerställa att funktionalitet inte har gått sönder och buggar inte smugit sig in i systemet.

### Typer av tester
* Enhets-tester. För varje model-klass finns en tillhörande test-fil där t.ex validering testas.
* Funktionella tester. För varje controller-klass finns en tillhörande test-fil där det testas att t.ex går att spara, hämta, uppdatera och ta bort data ur databasen.
* Integrations-tester. Dessa tester testar olika delar av systemet i sekvens, för att säkerställa att applikationens olika komponenter kan arbeta tillsammans. Exempelvis testning av att inloggning och uppgifter fungerar tillsammans.
* Användar-tester. Folk utanför projektet bjuds in för att testa applikationen. På så sätt kan buggar hittas som utvecklare är blinda för p.g.a. mycket kod-tittande.
