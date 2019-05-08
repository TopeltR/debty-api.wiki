## A/A testimine
Kasutajatele antakse samad testülesanded. Ootame samasuguseid tulemusi.

Veebileht on http://debty-frontend.s3-website.eu-north-1.amazonaws.com/#/

## Ülesanne 1
1. Registreeri uus kasutaja.
2. Lisa uusi sõpru.

### Oodatav tulemus
Pealehel liigutakse lingi "Register?" peale.
Täidetakse email, eesnimi, perenimi ja salasõna ning need salvestatakse nupuga "Register".
Valitakse alamleht "Contacts".
Otsitakse suvalisi inimesi, keda lisatakse vajutades nuppu "Add".

### Tulemused
**M 21**: Kasutaja tegi endale konto, mille abil sai sisse logida. Peale selle liikus ülevalt navigatsiooniribalt "Contacts" peale, kust oli võimalik lisada suvaline inimene.  
**M 19**: Kasutajale valmistas natukene segadust, et peaks otsima sõpru aga leiab kontaktid. Ülejäänud osa oli loogiline.  
**N 20**: Kasutaja arvas alguses, et kontaktid ja sõbrad on erinevad asjad. Ülejäänud oli ootuspärane.

## Ülesanne 2
1. Logi sisse kasutajaga "ingmar@liibert.ee" ja salasõnaga "ingmar".

### Oodatav tulemus
Pealehel logitakse sisse vastava kasutajaga sisestades andmed ja vajutades "Login".

### Tulemused
**M 21**: Kasutaja logis sisse antud kontoga ning nägi enda ees erinevaid üritusi ja võlgu. Kasutajal tekkis kohe huvi, ning tähelepanu äratasid rohelised CTA nupud.  
**M 19**: Kasutaja logis sisse ilma probleemideta.  
**N 20**: Kasutaja logis sisse ootuspäraselt.

## Ülesanne 3
1. Vaata, kes on sinu kontaktid (olles sisse logitud Ingmari kontoga?).
2. Üks sinu kontaktidest ostis sulle 6.60 euro eest süüa. Lisa selle kohta võlg rakendusse.
3. Muuda võla nime.
4. Kustuta võlg ära.

### Oodatav tulemus
Liigutakse kontaktide alamlehele, et vaadata oma praeguseid kontakte. Seejärel minnakse kas pealehele või võlgade alamlehele, kust saab "+" märgi abil alustada uue võla lisamist. Võla maksjat ja saajat vahetatakse nooltega nupu abil. Võlg salvestatakse nupuga "Save". Võlga hakatakse muutma vajutades "Edit", muudetakse võla nime ning vajutatakse "Save". Võlg kustutatakse nupuga "Delete".

### Tulemused
**M 21**: Kasutajal polnud probleemi leida ülesse endal olemas olevad kontaktid. Kasutaja soovis teha võla lisamist "Debts" alamkategooriast, sest see tundus talle olles contacts lehel intuitiivsem. Võlga luues tõi kasutaja välja, et _from_ ja _to_ väljad on keerulised selles mõttes, et igal pool mujal on receiver ja payer. Soovitas hoida sarnast stiili ka antud juhul. Võla muutmisega kasutajal probleeme polnud. Kustutamine oli samuti ootuspärane. 
**M 19**: Kasutaja eelistas lisada võlga pealehelt. Tõi samuti välja selles, et __from__ ja __to__ on natukene raskesti mõtestatavad võla mõistes. Muus osas probleeme ei tekinud.  
**N 20**: Proovis alguses kontaktide lehel klikkida inimese peale, et talle võlga lisada. Seejärel suundus võlgade lehele, aga ei saanud alguses aru, et pluss märk seal on klikitav. Võla lisamisel ajasid __from / to__ segadusse. Paremad oleks __debtor / receiver__.
## Ülesanne 4
1. Lähed 2 sõbraga päevasele reisile soome. Loo selle jaoks üritus.
2. Päevasel reisil ostab üks sõpradest lõunasöögi. Kõigi toidu maksmus oli erinev. Lisa selle kohta arve üritusse.
3. Sinu sõber ostab sulle trammipileti, sest sul endal pole raha. Lisa selle kohta arve üritusse. Pea meeles, et piletid maksavad teil sama palju.
4. Lisa kolmas arve üritusse, kus sina ise ei osale, kuid maksid selle eest.
5. Koosta üritusest võlad.

### Oodatav tulemus
Uut üritust alustatakse kas pealehelt või ürituste vaatest "+" märgi abil.
Avatakse eelmises ülesandes loodud üritus pealehelt või ürituste vaatest, kui see pole veel lahti.
Arveid sisestatakse vajutades nuppu "Add bill".
Kui inimeste osalus arves on võrdne, kasutatakse nuppu "Divide sum".
Arve salvestatakse nupuga "Save".
Üritusest tekkivaid võlgasid vaadatakse nupuga "Close event...". Võlad tekitakse nupuga "Close event".

### Tulemused
**M 21**: Kasutajale tundus jällegi intuitiivsem teha uut üritust events lehe alt. Navigeerides "Events" alamkategooriasse, leidis ta koheselt ülesse suure rohelise _+_ märgi, mille abil sai luua uut üritust. Ürituse avamiseks võttis ta kohe samuti "Events" kategooria lahti. Uurides, et miks mitte teha neid toiminguid läbi avalehe vastas ta, et avaleht on pigem kiireks navigeerimiseks ning hetkel tundus talle loogilisem käia läbi alamkategooriad. Kasutaja tõi välja uut võlga luues, et __calculate__ nupp võiks olla allpool __participant__ idest, sest see tundub tema jaoks loogilisem kui sai teada, mis vahe on _calculate_ ja _divide sum_ nupul. Võla loomisel tal probleeme ei tekinud ning sai samuti ta ka sulgeda üritust.  
**M 19**: Kasutaja tegi pealehelt uue ürituse, lisas sinna alla inimesed. Billide lisamisel kasutajal probleeme ei tekinud aga samuti soovitas _calculate_ ja _divide sum_ nupul teha parema joonduse või seletuse juurde panna.  
**N 20**: Arve lisamisel on __Calculate / Divide__ nupud segased. Võiksid olla tema arvates ära vahetatud. Võiks olla rohkem infot, mida mingi nupp teeb või väli tähendab (nt. __Buyer__ väli). Ürituse sulgemine läks ootuspäraselt.

## Ülesanne 5
1. Vaata kõiki oma võlgasid
2. Leia üks võlg, mida sa pead maksma
3. Kinnita võlg makstuks

### Oodatav tulemus
Avatakse kõikide võlgade vaade, kui see pole veel lahti.
Filtreeritakse võlgasid, et leida "Accepted" staatusega võlad või leitakse need käsitsi.
Nende hulgast valitakse üks väljaminev võlg ja avatakse see.
Võla vaates vajutatakse nuppu "I have paid"

### Tulemus
**M 21**: Kasutaja avas võlgade vaade "Debts" alamkategooriast. Kasutaja eelistas käsitsi võlgade leidmist, kuna neid polnud veel palju, kuid kinnitas, et suurema koguse juures tuleb filtreerimine kasulikuks. Lisaks uuris kasutaja veel pangalinkide kohta ning tõi välja, et selline lisa on hea kasutajatele. Kasutaja leidis ühe väljamineva võla endal ning pani selle makstuks. Küll aga avastas kasutaja, et enne "I have paid" nupu vajutamist oli total balance seis väiksem, kuid peale I have paid nupule vajutamist ei arvestatud makstud võlga maha.  
**M 19**: Kasutaja leidis "Debts" alamkategooriast ülesse oma võlad, peale mida sai ta panna märgitud makstuks selle.  
**N 20**: Kasutaja sai ülesandega ootuspäraselt hakkama.