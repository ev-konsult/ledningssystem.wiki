## Arbetsflöde för versionshantering

Vi har skapat en organisation som kallas för ev-konsult med ett centralt repository. Alla har skrivrättigheter men vi ska inte pusha direkt mot den. Istället så har alla en egen fork där man kan commita hur man vill. Efter man har gjort klart sin ändring gör man en pull request mot organisationens repo och en av de tekniskt ansvariga godkänner den.

[Tack till Rasmus Eneman, WP åk 3, för inspiration](https://docs.google.com/document/d/1HEOjPrNU2Y5KXCUPT_Sb9oeAtMeMfUrbswxkRRi-7f8/edit?pref=2&pli=1)

### Sätta upp repo för första gången
**1.** Gör en fork via github på organisationens repo (ev-konsult/ledningssystem)  
        
**2.** Klona ner din fork via git bash (byt ut till ditt användarnamn)  
```sh
    git clone https://github.com/DITT_USERNAME_PÅ_GITHUB/ledningssystem.git
```  

**3.** Lägg till organisationens repo som upstream
```sh
    git remote add upstream https://github.com/ev-konsult/ledningssystem.git
```  

**4.** Skapa en branch du kan sitta och jobba i. Detta är branchen du jobbar i. Du kan skapa flera branches om du så känner för det.
```sh
    git checkout -b develop
```

### Innan du börjar på en ändring
**1.** Se till att de senaste ändringarna är hämtade
```sh
    git pull upstream master
```

Se även till att din utvecklings-databas är uppdaterad med senaste datat. seeds.rb kan ha ändrats, men det speglas inte i din databas!
```sh
   rake db:reset
```

### När du är klar med en ändring
**1.** Se till att alla nya filer är med
```sh
    git add -A
```  

**2.** Se till att commita med ett bra meddelande. Följ vår [git commit-message convention](https://github.com/ev-konsult/ledningssystem/wiki/Git-commit-message-convention)Ex:
```sh
    refactor: Move is_logged_in? function to session_helper.rb
```  

**3.** Se till att din branch är uppdaterad med de senaste ändringarna innan du försöker göra en pull-request. Genom att använda rebase så försöker git göra om ändringarna som om de var gjorda efter de andra och kan förhoppningsvis ge mindre merges
```sh
    git pull --rebase upstream master
```  

**4.** OM DU FÅR **MERGE CONFLICTS**, GÅ VIDARE TILL STEG 5. annars, gå till steg 7  

**5.** git skriver ut vilka filer som det är konflikt i. Öppna varje fil och hitta <<<<<<<<<<<< HEAD efter där kommer dina ändringar listas fram till ========= då grupens ändringar ligger fram till >>>>>>>>>>. Försök lös konflikter eller ta kontakt med teknisk ansvarig.  
  
**6.** När du löst konflikterna så committar du med
```sh
    git commit -a --no-edit
```  

**7.** Pusha branchen till din fork, but ut branch-name till namnet på branchen du arbetat på 
```sh
    git push origin branch-name
```  

**8.** Gå till din fork på github. Där väljer du att skapa en pull request mot ev-konsult/ledningssystem master




