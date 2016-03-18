# Kravspecifikation

### 1. Funktionella **baskrav**
|ID|Krav|Status|Testbart|Prio.|Beroenden|
|----|-------|----------|----------|----|----------:|
|1.1|Skapa inloggningssystem|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|Inga beroenden|
|1.2|Lösenordshantering|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|1.1|
|1.3|Administrations verktyg|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|1.1|
|1.4|Nyhets-cms|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|Inga beroenden|
|1.5|Statistik-cms|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Låg|1.1|
|1.6|_Skapa ny Statistik_|Avbrutet(pga tidsbrist)|Ej påbörjat|Låg|1.7|
|1.7|Uppgifts-cms|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|1.1|
|1.8|Ge uppgifter|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|1.1, 1.7, 1.9|
|1.9|Befattningar/roller i systemet|Påbörjat|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|Alla baskrav|


### 2. Funktionella **extrakrav**
|ID|Krav|Status|Testbart|Prio.|Beroenden|
|----|-------|----------|----------|----|----------:|
|2.1|Kom-ihåg-funktion|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|1.1|
|2.2|Dokument hantering|Påbörjat|Påbörjat|Hög|Inga beroenden|
|2.3|Kalender|Ej påbörjat|Ej påbörjat|Låg|Inga beroenden|
|2.4|Ta sig till tidsrapportering|Ej påbörjat|Ej påbörjat|Hög|Inga beroenden|
|2.5|Användare kommer åt alla roller|Påbörjat|[Påbörjat](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Medel|1.9|
|2.6|Användare Kan lägga upp/ändra profilbild|Ej påbörjat|Ej påbörjat|Medel|1.1|
|2.7|Användare har utbildning tillagd|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|Inga beroenden|
|2.8|Rapportera händelse|Ej påbörjat|Ej påbörjat|Hög|1.7|
|2.9|Användarens meddelanden|Ej påbörjat|Ej påbörjat|Hög|1.7|
|2.10|Signera dokument|Ej påbörjat|Ej påbörjat|Medel|2.2|
|2.11|Kontaktperson åt användare|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Medel|1.1|
|2.12|Uppgiftstagare ändrar status på sina uppgifter|Klart|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Medel|1.1|

### 3. Användarvänlighet och designkrav
|ID|Krav|Status|Referenser|Prio.|Beroenden|Användartest|
|----|-------|---------|----------|----|----------|------:|
|3.1|Design för inloggningssida|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Anv%C3%A4ndartester)|Baskrav|Hög|1.1| Nr: 2|
|3.2|Design för administrationssida|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Anv%C3%A4ndartester)|Baskrav|Hög|1.3|
|3.3|Bekräftelse vid tex borttagning|Klart|x-krav|Hög|1.3|
|3.4|Design för startsida|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Anv%C3%A4ndartester)|Baskrav|Hög|1.5, 1.7, 1.9|
|3.5|Design för nyheter|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Anv%C3%A4ndartester)|Baskrav|Hög|1.4| Nr: 3|
|3.6|Design för arkivsida|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Anv%C3%A4ndartester)|Baskrav|Medel|2.2|
|3.7|Design för lista med meddelanden|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Anv%C3%A4ndartester)|Baskrav|Hög|2.9|
|3.8|Navigering|Klart|Baskrav|Hög|Inga beroenden| Nr: 2|
|3.9|Översättning|Klart|Baskrav|Hög|Inga beroenden|
|3.10|Tillgänglighet|Ej påbörjad|Baskrav|Hög|Inga beroenden| Nr: 6|

### 4. Säkerhets krav
|ID|Krav|Status|Referenser|Testbart|Prio.|Beroenden|
|----|-------|---------|----------|----------|----|----------:|
|4.1|Hashadelösenord till användarna|Klart|Baskrav|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|2.1, 1.1|
|4.2|Trafiken går över HTTPS|Klart|x-krav|Klart|Hög|Inga beroenden|
|4.3|CSRF-säkert|Klart|x-krav|Klart|Hög|1.1|
|4.4|XSS-säkert|Klart|x-krav|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation#xss-test)|Hög|1.1|

### 5. Icke-funktionella krav
|ID|Krav|Status|Ref.|Testbart|Prio.|Beroenden|
|----|-------|---------|----------|----------|----|----------:|
|5.1|Roller har skriv möjligheter|Klart|x-krav|Klart|Hög||