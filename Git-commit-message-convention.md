## Commit message convention
För att få en bra överblick över vad vi har gjort och hur projektet växer fram bör vi från och med nu följa en tydlig konvention för våra commits. Meddelanden skrivs alltid på engelska. Comitta ofta! Mallen för detta är:
```bash
    git commit -am "type: message"
```

Om ni har suttit och kodat tillsammans vid samma dator, lägg till vilka som har varit med i meddelandet.
Exempel:  
```bash
   git commit -am "feat w/@ad222kr, @mj223dg: Started implementation of the news CMS. Can add and remove articles"
```

### Type  
Enkel beskrivning av vad commiten handlar om. Lägg även gärna till en beskrivning om comitten omfattar en större ändring.
* **feat:** Ny funktionalitet som inte fanns förut, bör innehålla nya tester
* **fix:** Lösning av bugg eller annat problem. Bör innehålla eller ändra befintliga tester så att de inte går igen utan fixen
* **mig:** Migration. Ändring eller tillägg till databasen via migrationer.
* **docs:** Ändringar i dokumentation, ex README.md eller kommentering av kod
* **style:** Ändringar som ej har betydelse för koden, ex: white-space, formatering, radbrytningar etc.
* **perf:** Ändringar i koden som höjer prestanda
* **refactor:** Refaktorering av kod. Lägger varken till ny funktionalitet eller bugfix
* **test:** Lägger till tester som fattas
* **design:** Ändringar i CSS eller andra saker som endast påverkar utseendet av applikationen
* **git:** Ängringar i .gitignore eller merge-conflicts fix