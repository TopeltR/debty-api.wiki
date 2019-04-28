## I iteratsioon
* Arenduskeskkond (server, CI/CD[Travis], DB) - Loome eraldi stagingu keskkonna, mis hakkab Githubi repost võtma pushe ning jooksutab testid ja peale seda deployb @Rasmus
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

* ### Nädalate kaupa
  * #### 28.02 - 06.03
    * Liine
      * ✅ Üksiku debti lisamise vaade
      * ✅ Bills tabel üksiku eventi vaates
    * Rasmus
      * ✅ Eventide vaade - klikitavaks ja otsing
    * Ingmar
      * ✅ Autocomplete korda
      * ✅ Ühe eventi vaates editable fieldid
  * #### 07.03 - 13.03
    * Liine
      * ✅ Event -> Debts algoritm
    * Rasmus
      * ✅ Kõikide Debtide vaade
    * Ingmar
      * ✅ Bill-i lisamise vaade
  * #### 14.03 - 20.03
    * Liine
      * ✅ Events -> Debts objektide salvestamine
      * ✅ Pangakonto lisamise vaade
      * ✅ Ühe debti vaade
    * Rasmus
      * ✅ Contacts vaade
      * ✅ Debtide vaates sissetulevate ja väljaminevate debtide eristus
    * Ingmar
      * ✅ Ühe billi modal
      * ✅ Kasutajaprofiil
  * #### 21.03 - 27.03
      * Turvalisus - andmetele ligipääs
      * Liine
        * ✅ Accepting / declining debts (debts vaade ja debt vaade)
        * ✅ Debti vaate lõpuni tegemine (edit)
      * Ingmar
        * ✅ Pangalingid
        * ✅ Kasutajaprofiil not editing
        * ✅ Backend testimise alustamine
      * Rasmus
        * ✅ Contacts vaate ilusaks tegemine
        * ✅ Friend request notifications
  * #### 28.03 - 03.04
      * ✅ Back-end testid (v.a DebtDistribution)
      * ✅ Debtide staatused
      * ✅ Accept/decline
      * ✅ Maksmine
      * ✅ Close event
      * ✅ Front-end testid
      * ✅ Välja logimine
      * ✅ Debt balance

## III iteratsioon
* Eventsis tabeli asemel cardid varjudega
* Debts vaates tabelite kujunduse muutmine
* Evendi kustutamine, billide kustutamine, billist inimeste kustutamine
* Üritusest inimese eemaldamine
* Vormide valideerimine frontendis
* Backend andmete pärimisel rollid
* Backend mudelite kitsendused
* CI/CD AWS
* Globaalne optimeerimine
* Pakume võimalust optimeerida võlgu globaalselt kõigi kasutajate ja võlgade vahel

* ### Nädalate kaupa

  * #### 04.04 - 10.04
    * Liine
      * ✅ Globaalne optimiseerimise algoritm analüüs
      * ✅ Eventide ja debtide kustutamise nupud
      * ✅ Events vaates cardide peale
      * ✅ Fix Contacts
      * ✅ Formides required fields, max length
    * Rasmus
      * ✅ PostgreSQL andmebaasi peale rakendus
      * ✅ AWS Deploy
    * Ingmar
      * ✅ AddBill bug fixid
      * ✅ Kasutajaprofiil, avalehe varjud
      * ✅ Debts vaates tabel mobiilile + ümberkujundus
      * ✅ EventForm required fields

  * #### 11.04 - 17.04
    * Liine
      * ✅ API turvalisus + "rollid"
      * ✅ Kitsendused
    * Rasmus
      * ✅ CI/CD arendus
    * Ingmar
      * ✅ Formides type'id ja min lengthid
      * ✅ Required fieldide tärnid
      * ✅ Testida võlgade jaotuse toimimist

  * #### 18.04 - 24.04
    * Liine
      * ✅ Navbar highlight active nav
      * ✅ Allow commas in numbers analüüs
      * ✅ Debts notification ja mummukesed
    * Rasmus
      * ✅ CI/CD arendus
    * Ingmar
      * ✅ Delete people from bill, event
      * ✅ Spinnerid igale poole
    
    * Küsida globaalse optimisatsiooni kohta arvamust
    * Dummy useritega arvestamine debti elutsüklis
  * #### 25.04 - 01.05
    * Bughunt
    * Vana passwordi küsimine passwordi vahetamisel
    * Liine
      * ✅ Soovitused koodi kohta implementeerida
      * ✅ favicon teha
      * ✅ Pangalinke peab mitte täitma infoga kui panga kontot pole
      * ✅ Eemaldada dummy user debtist
      * ✅ Filtreerimine fixida debtide vaates
      * ✅ Debt staatuse muutmiste jaoks eraldi päringud - õiguste tõttu
    * Rasmus
      * ✅ Soovitused koodi kohta implementeerida
      * Domeen
      * ✅ CI/CD täiendamine (Front end CD ei teinud sest credentials uuenevad iga 30min tagant)
      * ✅ Doggo ipsum asendada register lehel päris tekstiga
    * Ingmar
      * ✅ Soovitused koodi kohta implementeerida
      * ✅ Required fieldid kujundada ümber
      * ✅ Add Bill'i nupud: Calculate from participations, Split sum equally between participants
      * Front-end store'd
   

