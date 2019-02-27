## I iteratsioon
* Arenduskeskkond (server, CI/CD[Travis], DB) - Loome eraldi statingu keskkonna, mis hakkab Githubi repost võtma pushe ning jooksutab testid ja peale seda deployb @Rasmus
* Andmebaasi skeem ja tabelid - alguses arendame projekti membased andmebaasi peale, kuni paneme stagingusse püsti andmebaasi. @Rasmus
* Kasutaja tegemine: email, password, firstName, lastName, bankAccount, bankAccountName @Ingmar
* Registreerumine @Liine
* Sisselogimine: autentimine @Liine
* Objektide loomine:
  * Event: title, users, guestUsers, bills, created, closed @Ingmar
  * Bill: title, description, users, guestUsers, buyer, sum, currency, billPayments @Liine
  * BillPayment: user, sum @Liine
* Rakenduse sisevaate MVP peamise funktsionaalsusega 
  * Pealeht @Rasmus
  * Sisselogimine  @Rasmus
  * Registeermine @Rasmus
  * Eventi loomine @Ingmar
  * Billi loomine
* Eventi vaade @Ingmar
* Kasutajaprofiil @Liine
* Kõikide eventide vaade @Liine

## II iteratsioon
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



## III iteratsioon
* Google liidestamine ja sellega sisselogimine
* Globaalne optimeerimine @Liine
* Pakume võimalust optimeerida võlgu globaalselt kõigi kasutajate ja võlgade vahel

