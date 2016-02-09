# Kravspecifikation

### 1. Funktionella krav
|ID|Krav|Status|Ref.|Testbart|Prio.|Beroenden|
|----|-------|---------|----------|----------|----|----------:|
|1.1|Skapa inloggningssystem|Klart|Baskrav|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|2.1|
|1.2|Lösenordshantering|Klart|x-krav|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Medel|2.1|
|1.3|Kom-ihåg-funktion|Klart|x-krav|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|2.1|
|1.4|Administrations verktyg|Klart|x-krav|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|2.1|
|1.5|Nyhets-cms|Klart|Baskrav|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|Inga beroenden|
|1.6|Skapa ny Statistik|Ej påbörjat|Baskrav|Ej påbörjat|Låg|1.7|
|1.7|Statistik-cms|Ej påbörjat|Baskrav|Ej påbörjat|Låg|Inga beroenden|
|1.8|Dokument hantering|Påbörjat|x-krav|Påbörjat|Hög|Inga beroenden|
|1.9|Uppgifts-cms|Ej påbörjat|Baskrav|Ej påbörjat|Hög|1.1|
|1.10|Kalender|Ej påbörjat|x-krav|Ej påbörjat|Låg|Inga beroenden|
|1.11|Ta sig till tidsrapportering|Ej påbörjat|x-krav|Ej påbörjat|Hög|Inga beroenden|
|1.12|Användare kommer åt alla roller|Påbörjat|x-krav|[Påbörjat](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Medel|1.4|
|1.13|Användare Kan lägga upp/ändra profilbild|Ej påbörjat|x-krav|Ej påbörjat|Medel|1.1|
|1.14|Användare har utbildning tillagd|Påbörjat|x-krav|Ej påbörjat|Medel|1.4|
|1.15|Rapportera händelse|Ej påbörjat|x-krav|Ej påbörjat|Medel|1.9|
|1.16|Användarens meddelanden|Ej påbörjat|x-krav|Ej påbörjat|Medel|1.1|

### 2. Användarvänlighet och designkrav
|ID|Krav|Status|Referenser|Prio.|Beroenden|
|----|-------|---------|----------|----|----------:|
|2.1|Design för inloggningssida|Klart|Baskrav|Hög|1.1|
|2.2|Design för administrationssida|Klart|Baskrav|Hög|1.4|
|2.3|Bekräftelse|Ej påbörjat|x-krav|Hög|1.5|
|2.4|Design för startsida|Klart|Baskrav|Hög|1.5, 1.7, 1.9|
|2.5|Design för nyheter|Klart|Baskrav|Hög|1.5|
|2.6|Design för arkivsida|Klart|Baskrav|Medel|1.8|
|2.7|Design för lista med meddelanden|Klart|Baskrav|Hög|1.16|
|2.8|Navigering|Ej påbörjat|Baskrav|Hög|1.1, 1.3, 1.5, osv|

### 3. Säkerhets krav
|ID|Krav|Status|Referenser|Testbart|Prio.|Beroenden|
|----|-------|---------|----------|----------|----|----------:|
|3.1|Hashadelösenord till användarna|Klart|Baskrav|[Klart](https://github.com/ev-konsult/ledningssystem/wiki/Testdokumentation)|Hög|2.1, 1.1|
|2.2|Trafiken går över HTTPS|Klart|x-krav|Klart|Hög|2.1|
|2.3|CSRF-säkert|Ej påbörjat|x-krav|Ej påbörjat|Hög|1.1|
|2.4|XSS-säkert|Ej påbörjat|x-krav|Ej påbörjat|Hög|1.1|

### 4. Icke-funktionella krav
|ID|Krav|Status|Ref.|Testbart|Prio.|Beroenden|
|----|-------|---------|----------|----------|----|----------:|
|4.1|Roller har skriv möjligheter|Ej påbörjat|x-krav|Ej påbörjat|Hög||