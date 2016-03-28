#Sammanlagd tid
|Iteration(vecka)|Skattad tid|Verklig tid|
|----|-------|------|
|1 (v.4)|20 timmar|11 timmar|
|2 (v.5)|20 timmar|20 timmar|
|3 (v.6)|20| 18 timmar|
|4 (v.7)|20| 13.5 timmar |
|5 (v.8)|20 | 8 timmar |
|6 (v.9)|20   |18.5 timmar |
|7 (v.10)|20|21 timmar|
|8 (v.11)|20|18.5 timmar          |
|9 (v.12)|20|17 timmar|
|Sammanlagt||**145.5 timmar**|

## Vecka 4
|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|----|-------|--------|------|----------:|----------:|
|    |Möte   |Handledning|Klart                  |0.5 timme|1 timme    |
|    |Teknik |Research och beslut om teknik|Klart|1 timme|2 timmar|
|    |Möte   |Kundmöte|Klart                     |1 timme|2.5 timmar|
|    |Dokuentation|Egen tidsrapport|Klart        |0.5 timme|0.5 timme|
|    |Dokumentation|Vision och risklista| Klar    |2 timmar| 1 timme       |
|    |Dokumentation|Kravlista| Ej påbörjat       | 1 timme| 0.5 timme    |
|    |Implementation| Nyhets-CMS  | Ej påbörjat  | 10 timmar| 0 timmar |
|    |Testning | Integration med Travis CI| Klart | ej planerat | 3.5 timmar|
|    |Testning | något | Ej påbörjat             | 4 timmar | timmar |
|     |         |       | **Totalt**             | 20 timmar | 11 timmar  |


Den här veckan har jag jobbat mindre än planerat. Implementation av nyhets-CMS har inte påbörjats. Nästa vecka får det planeras in 9 timmar extra för att komma ikapp tids-budgeten.

#Iteration 2 v. 5
|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|Krav|
|----|-------|------|----------:|----------:|---:|
|Möte|Kundmöte|Klart|3 timme| 3 timmar||
|Möte|Handledning|Klart|0.5 timme| 0,75 timme||
|Dokumentation|Färdigställa egen tidsrapport|Påbörjat|1 timme| 0.5 timme||
|Dokumentation|Färdigställa visionen|Klart|1 timme| 1 timme||
|Dokumentation|Kravspecifikationen fylls på|Klart|1 timme|0.5 timme||
|Dokumentation|Projektplanen fylls på|Klart|1 timmet|1 timme||
|Dokumentation|Risklista fylls på|Klart|1 timme| 1 timme||
|Dokumentation|Domänmodell UML färdigställs|Klart|1 timme|0.5 timme||
|Dokumentation|Peer Review|Klart|4 timmar|3 timmar||
|Dokumentation|Arbetsflöde versionshantering| Klart| Ej planerat| 1 timme |
|Implementation|Nyhets-CMS|Klart|10 timmar| 6,5 timmar |[1.6](https://github.com/ev-konsult/ledningssystem/wiki/Kravspecifikation)|
|Tester        |Nyhets-CMS|Klart|4 timmar |3 timmar ||
|Presentationer|Titta på andra gruppers presentationer|Klart|2 timmar| 3 timmar |
|**Sammanlagt**|||**27.5 timmar**|**25 timmar**|
|…|…|…|…|…| 

## Vecka 6
|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Implementation|Uppgifts-cms|Påbörjad|3 timmar |1 timmar |
|-|Implementation|Nya fält/information till användare|Klart|2 timmar| 2.5 timmar|
|-|Testning|Nya fält/information till användare|Klart|2 timmar|3.5 timmar |
| - | Möte |Handledningsmöte| Klart |0.5 timmar| 0.5 timmar |
|-| Implementation |Utbildningar till användare|Påbörjat|5 timmar| 3 timmar |
|-| Implementation |Kontaktperson för användare |Ej påbörjat|2 timmar| 5.5 timmar |
|1.6 - Skapa ny statistik | Implementering | Jobba med skapande av statistik | Ej påbörjat |6 timmar|  |
|1.7 - Statistik CMS | Implementering | Jobba med statistik-CMS | Ej påbörjat |4 timmar||
|1.7 - Statistik CMS|Testning|Ej påbörat |3 timmar||
|-|Dokumentation|Tidsrapport etc|Klart| 1 timme | 1 timme| 
|2.3|Implementation|Kalender, fixat merge-conflicts osv|Klart| Oplanerat| 2 timmar|
|**Sammanlagt**|||**20 timmar**|**18 timmar**|
Den här veckan hade vi tänkt påbörja ett CMS för statistik. Det fick dock läggas på is på grund av oväntade problem. Först strulade Active Record när vi skulle byta namn på ContactPeople till ContactPerson. På något sätt så döptes inte tabellen i databasen om. Sedan har det varit mycket fix med versionshantering på grund av merge-konflikter.     

## Vecka 7
|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|1.7|Implementation|Uppgifts-cms|Påbörjad|9 timmar |7,5 timmar |
|1.7|Testning|Testning av uppgift-cms| Ej påbörjat| 8 timmar|3.5 timmar |
||Implementation|Översättning vid felmeddelande|Klart|1 timme |1 timme |
|-|Möte         |Handledning|Klart|0.5 timmar|0.5 timme|
|-|Möte  |Kundmöte|Ej påbörjat|2 timmar| 1 timme |
||**Sammanlagt**|||**20.5**|**13.5**|
|…|…|…|…|…| 
 Den här iterationen fick lida lite tidsmässigt på grund av den andra kursen. Uppgiftsmodulen tog dock rätt så mycket tid, samt testerna för den. Hade tid över att sitta och pilla med issues men jag valde att lägga tiden på den andra kursen.

## Vecka 8
|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Möte|Handledning|Klart|0.5 timmar|0.5 timmar|
|-|Dokumentation|Skriva peer-review|Klart|2 timmar|2 timmar|
|-|Möte|Kundmöte|Ej påbörjat|2 timmar|1 timme |
|1.1|Implementation|Säkra åtkomst av resurser från oinloggade|Klart|2 timmar|1 timme|
|1.7|Implementation|Färdigställning av editering av tasks|Klart|Spontan|1.5 timme|
|   |Implementation|Fixa Issues|Ej påbörjat|14.5 timmar | 0 timmar|
||**Sammanlagt**|||**20**|**8 timmar**|
Den här iterationen har fått lida lite, både planeringen och den verkliga tiden. Detta på grund av sjukdom, därav kunde jag inte komma upp i de planerade timmarna..

# Vecka 9

|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|-|Möte|Handledning|Ej påbörjat|0.5 timmar|1 timme|
|-|Möte|Kundmöte|Ej påbörjat|2 timmar||
|2.2 - Dokumenthantering|Implementation|Tillägning av dokument|Ej påbörjat|3 timmar||
|2.2 - Dokumenthantering|Implementation|Filtrering av dokument|Ej påbörjat|3 timmar||
|2.2 - Dokumenthantering|Testning|Testning av tillägning av dokument|Ej påbörjat|2 timmar||
|1.9 - Roller|Implementering|Modeller och migrationer för roller|Klart|1.5 timmar|2 timmar|
|1.9 - Roller|Implementering|Ändringar i vy och controller för roller|Klart|1 timme|2 timme|
|1.9 - Roller|Fix|Fixa buggar och testfel som uppstod med rollerna|Klart|1 timme|2 timme|
|1.9 - Roller|Test|Test av rollers privilegier|Klart|1 timme|1 timme|
|1.9 - Roller|Design|Tooltips för att förklara roller|Klart|Spontant|2 timme|
|[Issue #167](https://github.com/ev-konsult/ledningssystem/issues/167)|Fix|Enum för rollnamn istället för hårdkodade strängar|Påbörjad|1 timme|2.5 timme |
|1.9 - Roller|Design(?)|Översättning av rollnamn till svenska|Klart|Spontant|1 timme|
|Statistik| "Implementation"|Pie-charts för lite statistik. Några hårdkodade, någon hämtad från databasen|Påbörjad|Spontant|2 timme|
|Dokumentation|Uppdatera tidsrapport, se över dok. efter feedback|Klart|Spontant||3 timmar|
|**Sammanlagt**||||**16.5 timmar**|**18.5 timmar**|

Eva tyckte på mötet att styrdokument skulle prioriteras den här veckan. 

# Vecka 10
|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|  |Möte| Handledning|Klart|1h|1.5h|
|  |Möte| Kundmöte|Klart|1h |1h |
|[#237](https://github.com/ev-konsult/ledningssystem/issues/237), [#252](https://github.com/ev-konsult/ledningssystem/issues/252), [#249](https://github.com/ev-konsult/ledningssystem/issues/249), [#246](https://github.com/ev-konsult/ledningssystem/issues/246), [#245](https://github.com/ev-konsult/ledningssystem/issues/245)|Implementation|Rester|Ej påbörjat|7h| 5h|
|Implementation|Access Control för statistik-sidan|Så man inte kommer åt statistik oinloggad|Klart|0.5h|0.5h|
|Implementation|[#239](https://github.com/ev-konsult/ledningssystem/issues/239)|Namn sparas vid felaktig inlogg|Klart|1h|1h|
|Implementation|[#223](https://github.com/ev-konsult/ledningssystem/issues/223)|Datepicked fix för andra browers|Klart|1h|1.5h|
|Implementation|[#244](https://github.com/ev-konsult/ledningssystem/issues/244)|Paginerings-antal för admins vy av alla användare|Klart|1h|2h|
||Tester|Manuella tester i grupp|Klart|2h|4h|
||Dokumentation|Uppdatera test-dokumentation|Påbörjat| 2h| 1h|
||Länkar till statistik|Ej påbörjat|↑Rester|1 h|1h|
||Länkar till lägga till uppgifter|Ej påbörjat|↑Rester| 0.5 h|0.5h|
||Uppdatera seeds|Ej påbörjat|↑Rester| 1h| 1h|
||Bug i prioritering|Ej påbörjat|↑Rester|1 h|1 h|
|Totalt| | | |20h | 21h |

## Vecka 11 Transition
|Krav|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|
|------|----|-------|------|----------:|----------:|
|  |Möte| Handledning|Klart|1h|1 h|
|  |Möte| Kundmöte|Ej påbörjat|1h ||
||Implementation| Refaktorering, kommentering av kod etc|Påbörjat| 2h | 3h|
||Dokumentation| Peer review |Klart |2h |2h|
||Presentation|Powerpoint till slutpresentation|Klart|3h|4h|
||Presentation|Slutpresentation|Klart|3h|3h|
|1.7|Fix|Paginering, bug vid förändring utav uppgifters statusar|Klart|1h|2h|
||Dokumentation|Påbörja slutrapporten|Klart|1h|1.5h|
||Dokumentation|Uppdatera dokumentation & issues|Klart|1h|1h|
||Dokumentation|Uppdatera vision|Klart|1h|1h|

|Totalt| | | **20h** | **18.5h**|

#Vecka 12
|Uppgift|Detaljer|Status|Skattad tid|Verklig tid
|----|-------|------|----------:|----------:|
|Möte|Kundmöte|Ej påbörjat|2 timmar|  timmar|
|Dokumentation|Egen tidsrapport|Klart|2 timmar|1 timmar|
|Dokumentation|Slutrapport|Påbörjad|12 timmar|10 timmar|
|Dokumentation|Uppdatera dokumentationen|Påbörjad|6 timmar|6 timmar||
||         |       | **Totalt**  |20 timmar|17  timmar|
