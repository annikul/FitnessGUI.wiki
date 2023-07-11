- Editing Qt Designerin avaaminen. Terminaaliin käskyt `intel` ja `pyqt6-tools designer` (ongelmia? kts. PyQt6-kirjastojen asennus - uudempi Mac)

- Luo uusi MainWindow tai jatka vanhaa

![Screenshot 2023-04-26 at 15 59 03](https://user-images.githubusercontent.com/122267866/234582681-2608a7fa-dd12-48e4-852f-55cdca60367b.png)


![Screenshot 2023-04-26 at 16 05 39](https://user-images.githubusercontent.com/122267866/234583992-56747e35-f328-4850-bbb5-a2fff0e5d290.png)

- nameLineEdit (1) on objekti ja se on luokan QLineEdit (2) jäsen. Luokka alkaa aina isolla. Ei ole käytössä alaviivoja. Seuraava sana alkaa aina isolla








## Valikon tekeminen

- Voit tehdä omia valikoita (1)
- Tiedoston alle voi tehdä alavalikoita esim. Sulje, Asetukset -> Kieli, Tulosta..., Yötila
- Aina jos toiminta avaa dialogia ikkunan tekstin perässä pitäisi olla 3kpl pisteitä. Esim. Tulosta… Jos menee vain lisävalikkoon ei tarvitse olla pisteitä.
- Aina pitää olla mainwindow, ei voi tehdä pelkästään dialogi ikkunaa.

<img width="309" alt="Screenshot 2023-07-06 at 19 24 45" src="https://github.com/annikul/FitnessGUI/assets/122267866/5a49991e-78f4-4b59-bb0c-14adafcdc467">

### Yötila
- Checkable (1.) kohtaan ruksi jos haluat käyttäjä saa valita käyttääkö ominaisuutta vai ei.
- (2.) toiminnon pikanäppäimet

<img width="391" alt="Screenshot 2023-07-06 at 19 43 52" src="https://github.com/annikul/FitnessGUI/assets/122267866/aa07d6b9-3687-489b-ab86-c06a75f8461f">

### Dialogi ikkunan ulkonäön tekeminen
- Valitse New Form. Vasen ylä nurkka.
- (1.) Valitse Dialog without Buttons. Greate. Aukeaa uusi ikkuna. (nappuloilla olevassa dialogi ikkunassa nappulat ovat yleensä väärässä paikassa) 

![Screenshot 2023-07-06 at 10 41 55](https://github.com/annikul/FitnessGUI/assets/122267866/07e74381-f63e-4829-b47d-eb7859a0da10)

- (1.) Label. (2.) Combo box. (3. ja 4.) Push Button

![Screenshot 2023-07-06 at 12 35 33](https://github.com/annikul/FitnessGUI/assets/122267866/535246b9-0560-47cc-8f25-c4a934fd623e)

- Nimeä kaikki kohdat selkeästi sen mukaan mitä ne tekevät.

![Screenshot 2023-07-06 at 12 35 38](https://github.com/annikul/FitnessGUI/assets/122267866/d3daef1c-2348-4b70-8d1a-80be2631d757)

