# Harjoitustyösuunnitelma

Tekijä: Jussi Surma-Aho

## Johdanto

Harjoitustyön pohjana on kaksi kurssia: Tietorakenteet ja algoritmit ja Käyttöliittymien ohjelmointi. Harjoitustyön idea tuli tietorakenteet ja algoritmit -kurssista, ja siellä oli tarkoituksena mitata kahden lajittelualgoritmin tehokkuutta. Käyttöliittymien ohjelmointi -kurssin yhteydessä tälle aiheelle luotiin käyttöliittymä, jolla voidaan helposti tehdä testauksia.

## Tekijästä

Algoritmikurssin puitteissa työssä oli kaksi tekijää: Jussi Surma-Aho ja Eero Latikka. Algoritmikurssi kuitenkin loppui monta viikkoa aiemmin, jonka jälkeen on pelkästään Jussi tehnyt ohjelmaa eteenpäin. Jussilla ei ole aiempaa C# tai UWP kokemusta.

## Yleiskuvaus

Valitut kaksi lajittelualgoritmia olivat kuplalajittelu (bubble sort) ja pikalajittelu (quick sort). Koodia kuitenkin on tarkoitus kirjoittaa niin, että muiden lajittelualgoritmien lisäys olisi helppoa.

Ennen lajittelualgoritmin suoritusta käyttäjältä täytyy saada taulukon koko, johon generoidaan satunnaiset numerot. Tätä varten toimii yksinkertainen TextBox. Käyttäjän sitten tarvitsee valita käytettävä algoritmi. Algoritmikurssille oli luotu vain kaksi painiketta eri algoritmille, mutta ohjelman laajentamista ajatellen on käytännöllisempää syöttää valittavat algoritmit ComboBoxille. Lopuksi käyttäjä painaa painiketta, joka lajittelee taulukon valitulla algoritmilla.

Lajittelun aikana otetaan aikaa lajittelun kestosta. Lopussa otetaan vielä iteraatioiden tai rekursioiden määrä, eli kuinka monta kertaa algoritmi on mennyt loppuun. Saadulla datalla ohjelma generoi käyrän. Kaavion x-akseli sisältää iteraatioiden määrän ja y-akseli taulukon koon. Jos aikaa jää, tullaan ohjelmaan tekemään toiminto, millä voidaan vaihtaa akseleille annettavia yksiköitä. Kaavion pohja piirretään ohjelman käynnistyessä vain kerran.

Lopuksi saatu data tallennetaan tietokantaan, jossa voidaan verrata tuloksia.

## Kohdeyleisö

Ohjelmaa ei todennäköisesti tulla käyttämään missään, mutta potentiaalinen käyttötarkoitus voisi olla devaajaryhmälle alusta, jonne voi viedä tehtyjä algoritmeja helposti testattavaksi. Tämä kuitenkin vaatisi paljon muutakin kuin pelkästään tämä, eikä todellakaan ole tavoitteena tehdä. Jatkokehitystä tuskin tulee tehtyä.

## Käyttöympäristö ja käytetyt teknologiat

Ohjelma tehdään C#-kielellä UWP-alustalle. Ohjelmaa ei julkaista Windows Storeen.

## Työnjako ja aikataulutus

Suunnitelma: Jussi Surma-Aho
Lajittelualgoritmien toteutus: Jussi Surma-Aho
Graafin toteutus: Jussi Surma-Aho
Loppuraportti: Jussi Surma-Aho

työtä tehää iham mite huvittaa

## Mock-up

![Mock-up](https://github.com/Sahoju/algoritmiui/blob/master/algoritmiui.jpg?raw=true)