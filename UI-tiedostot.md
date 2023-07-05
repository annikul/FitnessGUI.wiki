# UI-tiedoston kääntäminen

Komennolla pyuic6 mainwindow.ui -o MainWindow.py luodaan Python-tiedosto ohjelman pääikkunaa varten käyttöliittymätiedostosta (ui)


<img width="669" alt="Screenshot 2023-07-05 at 14 44 06" src="https://github.com/annikul/FitnessGUI/assets/122267866/710462cd-0e9a-4efe-810a-630a00681422">

`.ui`- tiedostosta käännetyn Python-sovelluksen heikkoutena on se, että tiedostoon käsin kirjoitetut ohjelmarivit häviävät, mikäli `.ui`-tiedostoa muokataan ja se käännetään uudelleen. Tämän voi estää jakamalla sovellus moduuleiksi, jossa käyttöliittymän elementit tuodaan `import`-komennolla varsinaisen toiminnallisen ohjelmakoodin sisältämään tiedostoon. Toinen vaihtoehto on se, että `.ui`-tiedostoa ei käännetä, vaan se ladataan erillisellä komennolla sovelluksen määrittelevässä luokassa.

# UI-tiedoston lataaminen sovellukseen

Monimutkaisemmissa sovelluksissa saatetaan käyttää useita eri tiedoissa määriteltyjä `.ui`-tiedostoja erilaisten ikkunoiden muodostamiseen. Seuraavassa koodikatkelmassa on minimalistinen esimerkki, miten käyttöliittymä ladataan ja sen kontrollit ja indikaattorit määritellään. Kontrollilla (Control) tarkoitetaan käyttöliittymän elementtiä, johon syötetään tietoa tai jonka avulla hallitaan sovelluksen toimintaa. Indikaattori taas on elementti, joka näyttää käyttäjälle tietoja datasta tai sovelluksen tilasta.

