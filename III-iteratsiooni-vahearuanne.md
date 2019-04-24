# Vahearuanne
## Tehtud töö ja iga tiimiliikme roll
### Liine
  * API piirangud
  * Ürituse kustutamise võimalus
  * Võla kustutamine ürituses
  * Back-endi API muudatuste ümber toomine
  * Uue võla teavitused, listides märked kui võlg ootab tegevust kasutaja poolt
  * Koodi refaktoreerimine
  * Aktiivse tabi nägemine navbaris, disain
### Rasmus
  * Request mappingu muutmine üldisemaks
  * Koostas S3 bucketisse front-endi ja back-endi AWS EC2 syncimise gradle taskid.
  * Konfigureeris AWS EC2 rakenduse tööks
  * Konfigureeris RDS-i kasutamise rakenduses (Postgresql)
  * Pani rakenduse suhtlema S3 <-> EC2 <-> RDS
  * Tegeles CI/CD ehitamisega
### Ingmar
  * Ürituses arve lisamise modali bugide parandus
  * Vaadete (avaleht, üritused, võlad, ühe ürituse vaade) ühtsele kujundusele viimine
  * Vormide valideerimine ja tüübid
  * Võlgade jaotuse testimine
  * Inimeste kustutamise funktsionaalsus üritusest ja arvest
  * Spinnerite lisamine laadimisel
## Probleemid
  * Ei ole veel saanud nimekirje lahendumist AWS Starter Accountiga tööle.
## Kahe viimase nädala plaan
### 14 nädal
  **Rasmus**  
  * Lahendada nimekirje probleemid  

  **Liine**  
  * Dummy userid debti elutsüklis ja optimeerimise algoritmis - nendega seotud võlgasid ei tohiks muuta ning debti staatus ei tohiks oodata nende taga

  **Ingmar** 
  * asd  

### 15 nädal
  **Rasmus**  
  * Panna CI/CD täielikult tööle
  * Gradle deploy viimistlemine  

  **Liine**  
  * Globaalne optimeerimine ?

  **Ingmar** 
  * to
  