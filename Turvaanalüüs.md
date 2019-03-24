# Turvaanalüüs

## SQL Injection
SQL Injectioni vastu oleme turvatud. Kui kasutaja üritab sisestada String väljale SQLi, siis server ei luba käsul läbi minna, sest tuvastas semikooloni. Kui tegemist on hoopis muud tüüpi väljaga, siis päring katkestatakse, sest andmetüübid ei matchi (näiteks kui Integer väljale üritatakse kirjutada SQL Stringina).
![sql injection](https://www.upload.ee/image/9724529/SQL.PNG)

## Data Access
Meie rakenduses on hetkel võimalik igaühel, kes on sisse logitud, pääseda ligi kõigi andmetele. Turvaviga läheb peatselt parandamisele.
![data access](https://www.upload.ee/image/9724534/data.PNG)

## Muud turvalisuse aspektid

### Äriloogika ja ligipääsu tase
* Ei saa välja logida
* Hetkel on võimalik kõikidele tekitada võlgu
* Kõik saavad lisada võlgu juurde
* Kõik saavad muuta üritusi
* Reset password nupp puudub
* Kui sa saad kasutaja kontole ligi, saad passwordi ära muuta
### Süsteemi tase
* Kõik paroolid hashitakse kasutada BCrypt algoritmiga, mida soolatakse 11 korda.
* Puudub andmete logimine
