# Koodaus

Unix-filosofia korostaa pienten, yksinkertaisten, selkeiden, laajennettavien ja modulaaristen ohjelmien hyvyyttä. Näitä ohjelmia on helppo ylläpitää ja uudelleenkäyttää ja nämä on mahdollista myös muille kuin alkuperäiselle tekijälle. 

Modulaarisuus ja rakenteellisuus (engl. Composability) on ajatus siitä, että kokonaisuus koostuu monista pienemmistä paloista. Legopalikka tarjoaa tyypillisesti ainakin kaksi rajapintaa ja siitä on helppo nähdä millaisia palikoita tähän voi kiinnittää. Sama ajatus on koodauksessakin 

Avoimuus on toinen läpikantava teema koodauksessa. Sekä henkilökohtaisena että organisaatiollisena tavoitteena. Tässäkin on tietysti monta näkökulmaa, mutta itse olen viehättynyt siitä ajatuksesta että yhdessä tässä mennään ja että ei mulla oo tavoitteena tehdä mitään sellaista minkä voisin omistaa ja myydä kalliilla muille. Tuo ajatus siitä että töitä kyllä piisaa on näkynyt aika pitkään ja noita ohjelmia ja ohjelmointikieliä kehitellään avoimuuden hengessä ilman kaupallisia haaveita. Tätä avoimuuden hyvyyttä tukee myös [tutkimus](http://www.sciencedirect.com/science/article/pii/S0092656615300052). 

> However, the personality trait most strongly correlated with programming ability was not introversion or conscientiousness, but openness: a trait that's related to being creative and imaginative. What's more, over time to the present day, openness has become a more important correlate of programming ability, while conscientiousness has become less important.

[Lisää ohjelmoinnista käytännössä](/anttitakalahti/Koodikoulu/wiki/Ohjelmoinnista).

## Skriptaus

Skriptaus on ohjelmien automatisoitua käyttöä. Niin sanottu putkittaminen on yksi keskeisimpiä suunnitteluperiaatteita unix-filosofiassa. Yhden ohjelman tuloste menee toiseen ohjelmaan syötteeksi.

`curl -s https://twitter.com/intent/user?screen_name=alexstubb|grep "/alexstubb/status/"|head -1|cut -d'"' -f2|cut -d '/' -f4` on komentosarja joka käyttää ohjelmia curl, grep, head ja cut. Tätä ei ole tarpeen ymmärtää, vaan tässä tärkeää on ajatus siitä että curl on ohjelma joka lukee annetun nettisivun ja tulostaa sen. Grep etsii tekstistä annettua pätkää ja tulostaa ne rivit, joilta se löytyy. Head -1 listaa tekstin riveistä ensimmäisen. Tässä -1 on parametri, eli ohje ohjelmalle. Välilyönti erottaa tekstin niin että ensimmäinen sana on ohjelma ja loput ovat sen parametreja. Eri ohjelmilla on eri määrä parametreja. Lopulta ohjelma cut leikkaa tekstin annetun erottimen -d mukaan ensin lainausmerkkien mukaan ja lopulta /-viivan mukaan. Näin saadusta pätkästä tulostetaan ensin toinen ja lopuksi neljäs kohta.

Skriptaus on siis ohjelmien käyttöä ja pienten ohjelmien yhdistämistä laajemmaksi kokonaisuudeksi. Tässä tapauksessa saatiin Alex Stubbin viimeisimmän twiitin tunnistava numerosarja ilman että tarvitsi koodata mitään. Myös koodauksessa kannattaa minimoida työn määrää, koska kaikki maailman ohjelmat on jo tehty.

## Ohjelmistosuunnittelu

Ohjelmistosuunnittelu liittyy kiinteästi koodaukseen. Myös ohelmistosuunnittelussa kannattaa jatkaa unix-filosofian tiellä ja tehdä ohjelmien yhteiskäytöstä helppoa. Tämä on sitä avoimet rajapinnat -keskustelua, jossa Viro lähti tekemään modulaarista säkkiä erilaisia kyvykkyyksiä ja Suomi osti valmiita ohjelmia ns. avaimet käteen periaatteella. Viro sai pussillisen legoja ja Suomi sai monta kallista ohjelmistoa, joista jokaiseen on erikseen tehty kirjautuminen, tietojen muokkaus ja tulostaminen. Jokainen toiminnallisuus on maksettu moneen kertaan, eikä tuotosta voi käyttää helposti osana uutta, laajempaa, kokonaisuutta. Usein myös käyttö on maksullista ja se on hinnoiteltu käyttäjäkohtaisella lisenssillä.

Lisää unix-filosofiasta englanniksi: [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy)