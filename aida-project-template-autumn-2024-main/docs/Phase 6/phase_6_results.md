## Phase 6 (Deployment Plan)
- Tavoitteena on ottaa parhaiten suoriutunut malli, eli tässä tapauksessa Gradient boost, käyttöön tuotantoympäristössä. Malli tuotti testauksissa parhaat tulokset jotenka sen jatkojalostaminen on paras ratkaisu. Mallin korkea ennustetarkkuus ja kyky käsitellä ei-lineaarisia suhteita tekevät siitä parhaan valinnan.
- Käyttöympäristöksi olisi hyvä valita jokin pilvipalvelu kuten AWS tai Microsoft Azure. Tämä mahdollistasi mallin skaalaavuuden hyvinkin suurille määrille dataa.
- Mahdollinen REST API:n luominen. Tämä mahdollistaisi mallin ja muiden mahdollisten sovellusten välisen viestinnän helposti ja joustavasti. Sen avulla olisi helppo jakaa mallin tarjoamaa dataa alustasta riippumatta luoden mahdollisuuksua integroida malli tehokkaasti esimerkiksi mobiilisovellukseen.

### Monitoring

- Mallin suorituskykyä ja tarkkuuta tulisi seurata jatkuvasti. Esimerkiksi vertaamalla mallin ennusteita todellisiin myyntihintoihin voidaan pysyä kartalla siitä, kuinka lähellä oikeita summia ollaan.
- Myös API:n suorituskykyä olisi hyvä seurata esimerkiksi vasteaikojen osalta.
- Jonkinasteinen lokityökalu olisi hyvä implementoida jotta tärkeät tapahtumat saataisiin tallennettua lokitietoihin joista niitä olisi helppo tutkia.

### Plan maintenance

- Tärkein "huoltotoimenpide" on eittämättä mallin aikaperusteinen uudelleenkoulutus. Säännöllisesti malli tulisi uudelleenkouluttaa uusilla tiedoilla, jottan se pysyisi ajantasaisena sekä tarkkana.
- Tähän voitaisiin käyttää automaattisia työkaluja kuten Kubeflow.
- Myös mallissa käytettävää dataa tulee seurata. Mikäli mallin ennusteet alkaisivat heikkenemään, voisi se implikoida datan muuttumista tai heikkenemistä.



How is the model implemented into production use?

Malli toteutetaan REST API:na, mikä mahdollistaa sen helpon integroinnin muihin sovelluksiin. API julkaistaan pilvipalvelimelle, jossa se vastaanottaa syötteitä, prosessoi ne ja palauttaa ennusteet reaaliajassa

What production service platform will be used?

Alustoja kuten AWS tai Azure

How to upload a model to a production server?

Deployment voi tapahtua palveluntarjoajan (AWS/Azure) työkalujen kuten AWS Sagemakerin tai Azure ML:n avulla.

How to upload new data to the production server?

Dataa voi syöttää API-rajapintojen kautta tai eräajona uudelleenkoulutusta varten.

What kind of user interface will the application be?

Käyttöliittymänä toimii verkkopohjainen hallintapaneeli tai mobiilisovellus, jossa käyttäjät voivat syöttää tietoa ja saada ennusteita. Käyttöliittymä visualisoi tulokset kuten ennusteet hinnasta.

Wonder who will use the model?


Mallia käyttäisivät autoliikkeet, hinnoitteluanalyytikot ja startup-yritykset käytettyjen autojen markkinoilla. Myös konsultointiyritykset ja päättäjät voivat hyödyntää ennusteita hinnoittelustrategioiden ja markkina-analyysien laatimiseen.

Projektin tavoitteena oli analysoida Yhdysvaltain käytettyjen autojen markkinoita ja tarjota arvokkaita näkemyksiä eri sidosryhmille, kuten jälleenmyyjille, startup-yrityksille ja konsultointiyrityksille. Päätavoitteita olivat:
-	Tunnistaa keskeiset tekijät, jotka vaikuttavat käytettyjen autojen hintoihin.
-	Ymmärtää hintatrendit ja alueelliset vaihtelut.
-	Kehittää ennustemalli, joka suosittelee markkinahintoja.
Onnistumista mitattiin lähinnä mallin ennustetarkkuudella, mutta myös omalla fiiliksellä.

Ensimmäisten kolmen vaiheen pienen yskinnän jälkeen vauhtiin päästiin ja viimeiset kolme vaihetta sujuivatkin paljon jouheammin. Lieviä vaikeuksia tuotti aikataulujen sovittaminen normaaliin elämään sekä pari sairaspäivää. Huomasimme myös että koneen laskentateho on isossa roolissa ja tehokkaammilla vehkeillä olisimme todennäköisesti pystyneet luomaan tarkempaa mallia, sillä nyt jouduimme hieman rajoittamaan mallille syötettävää dataa laitteistorajoitusten vuoksi.
Kokonaisuutena projekti kuitenkin saatiin maaliin, ja reitti jalostaa tästä eteenpäin halutessa löytyy. 

