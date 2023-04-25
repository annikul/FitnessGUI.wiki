# Alkutoimet
Sovelluksen käyttöliittymä tehdään Qt6-työkaluilla. Niiden asennusta varten tehdään Python-virtuaaliympäristö. Sen pitää käyttää Python versiota 3.9, uudempia versioita ei ole tuettu PyQt6-kirjastoa käytettäessä.

## Virtuaaliympäristön luominen
Virtuaaliympäristön luominen vaatii PowerShell-skriptien suoritusoikeudet Visual Studio Codea käytettäessä. Ne annetaan PowerShell-ikkunassa, joka on avattava järjestelmänvalvojana. Oikeus annetaan seuraavasti: `Set-ExecutionPolicy - ExecutionPolicy RemoteSigned` (komento tarvitsee antaa vain kerran).

Virtuaaliympäristö luodaan Visual Studio Coden Powershell Terminaali-ikkunassa komennolla: `python -m venv venv`joka luo projektin hakemistoon alihakemiston `venv`, jonne tarvittavat ulkoiset kirjastot ladataan. 

MAC venv toimii heti.

(Windows Virtuaaliympäristö aktivoidaan luonnin jälkeen `venv\Scripts`-hakemistosta löytyvän `Activate.ps1`- skriptin avulla. Terminaalissa voi antaa Skripts-kansiossa komennon `.\Activate`, jolloin virtuaaliympäristö on aktiivinen. Tämän lisäksi kannattaa tarkistaa, mitä Python-tulkkia VS Code käyttää.)

![Screenshot 2023-04-24 at 12 13 22](https://user-images.githubusercontent.com/122267866/233953115-2d102506-5c09-4dcf-8231-55986c2353eb.png)

## PyQt6-kirjastojen asennus 
PyQt6 on työpöytäsovellusten luomiseen tarkoitettu kirjasto, joka hyödyntää Qt Designer -ohjelmalla piirrettyjä käyttöliittymiä.

### Vanha Mac tai Windows
Varsinainen kirjasto asennetaan komennolla `pip install PyQt6` ja työkalut `pip install pyqt6-tools`

Qt Designer-ohjelma, jolla käyttöliittymät luodaan löytyy virtuaaliympäristön hakemistossa `Lib\site-packages\qt6_applications\Qt\bin\designer.exe`

### Uudempi Mac
PyQt6 ei toimi uudemmissa Macin koneissa. Pitää huijata konetta huonommaksi.
Avaa VScode  suorita terminaalissa seuraavat käskyt 
- `intel` sen jälkeen "source venv/bin/activate" jotta saat venvin.
- Kun haluat käyttää toolsia suorita terminaaliin "pyqt6-tools designer".
- Aja koodi laittamalla terminaali esim. "python app.py"
- Terminaaliin "'arch" näyttää onko käytössä mac (arm64) vai intel (i386)
- python -V = kertoo mikä Python versio on käytössä python -V




 
