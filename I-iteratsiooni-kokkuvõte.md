# I iteratsiooni kokkuvõte

### Mis sai tehtud? 
* Arenduskeskkond (server, CI/CD[Travis], DB) - Arenduskeskkond on põhimõtteliselt valmis. Serveriks võtsime esialgselt kasutusele GCP Computation engine aga seoses GCP firewalli probleemidega liikusime ümber teisele serverile. Täna käib buildimine Travisega. 
* Andmebaasi skeem ja tabelid - Skeem on olemas ning andmebaas töötab. 

* Back end:
  * API põhimõtteliselt valmis
  * Saab luua ja küsida erinevat moodi Evente, Debte ja kasutajaid. 
  * Implementeerisime sisselogimise ja registreerimise Spring Security-ga.
* Front end:
  * Sisselogimise vaade
  * Registreerimise vaade
  * Avalehe vaade
  * Kõikide eventide vaade
  * Ühe eventi vaade
  * Eventi loomise vaade

### Mis jäi tegemata?
* Eventi vaade poolik
* Kõikide eventide vaade poolik
* Billi loomine
* Kasutajaprofiil

### Iga tiimiliikme roll ja tehtud töö
Jagasime ülesandeid sõbralikult ning vastavalt suurusele. Kui vaadata seda, et ühe objekti loomiseks kulub minut ning mõne teise taski jaoks kulub tunde, siis üritasime siluda vastavalt töödele. 
* Liine
  * Back-endis: Event, Bill, BillPayment entityd; UserRepository; UserControlleris login ja register; algne H2 andmebaasi seadistus.
  * Tegi Spring Security setupi, et saaks autentida vastu andmebaasi. Cookie loomine. Registreerimine backendis automaatse sisselogimisega. Corsi config.
  * Front-endis: registreerimislehe vaade, ühe ürituse vaade
* Ingmar
  * Lõi Event, Person, BankAccount, Debt entity-d
  * Lõi EventService, EventControlleri, EventRepository ja lisas põhilised operatsioonid Eventide salvestamiseks ja küsimiseks
  * Lõi DebtService, DebtControlleri, DebtRepository ja lisas põhilised operatsioonid Debtide salvestamiseks ja küsimiseks
  * Vue projekti, axiose konfigureerimine (cookiede salvestamine ja kaasasaatmine päringuga)
  * Tegi sisselogimise vaate, kodulehe vaate ja ürituse loomise vaate  
* Rasmus
  * Tegeles kõikide eventide lehe loomisega
  * Tegeles serveri poole ülesse seadmisega
  * Tegi Travisega CI ning hetkel ei jõudnud teha CD, sest tuli keerukusi tulemüüriga
  * Koostas andmebaasi skeemi ning kirjutas kokku schema sellele
  * Tegeles mälus oleva andmebaasi ümber tõstmisega remotes asuva andmebaasi peale. 

### II iteratsiooni plaan
* DevOps

  * CI/CD - Continuous integration and continuous delivery
  * Domeen seadistada (debty.ga)
* Back end:

  * Algoritm optimiseerimiseks: jaotab, kes kellele maksab võla. Toimub ka võlgade optimeerimine ühe Eventi siseselt, mis tähendab, et kui näiteks Ingmar on võlgu Liinele 5 euri ja Liine on võlgu Rasmusele 6 euri, siis optimeerimise tulemusel on Ingmar võlgu Rasmusele 5 eurot ja Liine 1 euro.
  * Eventi üleminek Debt objektidele.
  * Debt-ide sidumine Evendiga
  * Võlgade aktsepteerimine / äraütlemine - kui kasutajale tekib võlg, siis peab ta selle aktsepteerima või sellest äraütlema
* Front end:

  * Pangakonto lisamine pärast registreerumist
  * Implementeerida ürituse või võla nimetuse järgi otsimine
  * Kõikide debtide vaade
  * Ühe debti vaade
  * Debti aktsepteerimine või äraütlemine (linnuke või x)
  * Eventi vaate lõpetamine
    * Inimeste lisamine / kustutamine
    * Billide lisamine / muutmine / kustutamine (popup / modal)
  * Kasutajaprofiil
    * Kasutajaandmete muutmine
      * Parool
      * Nimi
      * Pangakonto
  * Võlad, võlgade maksmine ehk pangalingid

### Kuulajate soovitused
* Kasutajatel võiks olla sõbrad, keda nad saavad lisada üritustesse
* Võlgade vaade