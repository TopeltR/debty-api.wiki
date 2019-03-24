# Turvaanalüüs

## SQL Injection
SQL Injectioni vastu oleme turvatud. Kui kasutaja üritab sisestada String väljale SQLi, siis server ei luba käsul läbi minna, sest tuvastas semikooloni. Kui tegemist on hoopis muud tüüpi väljaga, siis päring katkestatakse, sest andmetüübid ei matchi (näiteks kui Integer väljale üritatakse kirjutada SQL Stringina).
![sql injection](https://www.upload.ee/image/9724529/SQL.PNG)

## Data Access
Meie rakenduses on hetkel võimalik igaühel, kes on sisse logitud, pääseda ligi kõigi andmetele ja ka muuta kõigi andmeid. Tegime alguses nii, et front-endis oleks kiirem prototüüpida ja mõned funktsionaalsused nagu kontaktide lisamine ning küsimine polnud back-endis implementeeritud (seetõttu pidi küsima serverilt kasutaja sõprade asemel näiteks kõiki kasutajaid). Kui kõik funktsionaalsused on implementeeritud, siis saab parandada turvavea.
![data access](https://www.upload.ee/image/9724534/data.PNG)

## Muud turvalisuse aspektid

### Äriloogika ja ligipääsu tase
* Ei saa välja logida
  * Kui arvutit kasutavad mitu inimest, saavad teised ligi sisselogitud kasutaja andmetele
* Hetkel on võimalik kõikidele tekitada võlgu
  * Selle leevendamiseks teeme accept/decline funktsionaalsuse. Kasutajad peavad nõustuma võlaga, mis neile lisatakse.
* Kõik saavad lisada/kustutada ürituses siseselt arveid
* Kõik saavad muuta ja kustutada üritusi
  * Tegelt peaks saama seda teha ainult ürituse looja
* Reset password nupp puudub
* Kui sa saad kasutaja kontole ligi, saad passwordi ära muuta
  * Turvalisuse suurendamiseks peaks saatma kinnituskirja e-mailiga
### Süsteemi tase
* Kõik paroolid hashitakse kasutada BCrypt algoritmiga, mida soolatakse 11 korda.
* Puudub andmete logimine
