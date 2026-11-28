# h6 wifi
## a) Wifi challenge lab harjoitukset

- Tehtäviä tuli tehty virtuaalikoneella **WiFiChallenge Lab v2.5.1**. Virtuaalikoneen sai tuotua omalle virtualboxiin opettajan antamista materiaaleista.
VirtualBoxin vasemmasta yläreunasta File -> Import Virtual Appliance ja avautuvasta virtuaalikoneen tiedosto.

<img width="508" height="185" alt="{BBF84A7B-3C65-44C2-8EBD-566428F581C7}" src="https://github.com/user-attachments/assets/aff86575-4010-450a-bb87-23a1d04846ac" />

- Hyvä sanoa vielä tässä, että minulla on siis nolla kokemusta näistä asioista, joten lähdin tehtävään tekemällä alusta lähtien "recon" kohdasta. Ja käytin wifichallenge labin walkthroughta guidena.

01. What is the channel that the wifi-global Access Point is currently using?

- Lähdin työstämään ohjeen mukaisesti ensimmäistä osaa luomalla oman hakemiston **wifi**. Josta sitten lähdin käyttämään komentoja.

````
sudo airmon-ng start wlan0
sudo airodump-ng wlan0mon -w ~/wifi/scan --manufacturer --wps --band abg
````
<img width="832" height="565" alt="image" src="https://github.com/user-attachments/assets/22c547a6-489b-469c-b58a-de0646089e07" />

<img width="1152" height="577" alt="image" src="https://github.com/user-attachments/assets/a2f04714-868d-40e8-9aff-f56f52685d1a" />

- Lähdin testaaman tuota ch -kohtaa eli minun tilanteessa 44 wifi challengeen.

<img width="374" height="252" alt="{42BF4CC7-0E4A-471D-B2E9-D2193F0E1845}" src="https://github.com/user-attachments/assets/d906d8f7-a155-4482-b9f0-a6b7f76ff24b" />

- Se siis onnistui eli oikein.


02. What is the MAC of the wifi-IT client?

- Tarkastellaan listasta wifi-it nimistä clienttiä.
- Ajetaan sama aikasempi **sudo airodump-ng wlan0mon -w ~/wifi/scan --manufacturer --wps --band abg**. Tällä saadaan selville wifi it kanava jota voidaan tarkemmin tutkia. Seuraavalla muokatulla komennolla **sudo airodump-ng wlan0mon -w ~/wifi/scanc11 --manufacturer --wps -c11.**

<img width="1131" height="25" alt="image" src="https://github.com/user-attachments/assets/ab79423a-f1b3-4810-baff-08acd41900c8" />
<img width="1140" height="455" alt="image" src="https://github.com/user-attachments/assets/2c7975e3-2148-4b68-bf20-c7cdf7f6118d" />

- Sitten tiedetään BSSID- osoite niin tarkastellaan listalta sen MAC-osoite eli kuvan alimmalta riviltä **MAC-osoite 10:F9:6F:AC:53:52**

03. What is the probe of 78:C1:A7:BF:72 that follows the format of the other networks in the range (wifi-)?

- Tehtävän saa katsottua edellisen tehtävän samasta taulukosta. Tarkemmin nuo kaksi kohtaa halutaan tarkastella lähempää eli
<img width="863" height="56" alt="{E3C5286E-F2F4-4086-B88C-0483F603EDD4}" src="https://github.com/user-attachments/assets/4e7e1833-d008-4fe8-9c16-f6ffb86e04fc" />

- Eli tuo wifi-offices on mitä etsittiin.

04. What is the ESSID of the hidden AP (mac F0:9F:C2:6A:88:26)?

- Tein tässä ohjeen mukaisesti ja sain suoritettua. Eli piti löytää mac-osoitteeseen piilotettu ESSID.
<img width="1045" height="572" alt="image" src="https://github.com/user-attachments/assets/4c6028e9-8372-4d0a-a77e-16ebd27ef01f" />

- Eli etsitty ESSID oli tuo **wifi-free**

- wifilab challenge antaa kyllä oikean tuloksen siitä.

<img width="371" height="115" alt="{96D14BA7-000F-4FFA-B1FE-7D6632A75CE9}" src="https://github.com/user-attachments/assets/f50701bd-1bf8-4ac7-b95f-6637f5aca09c" />


## b) Mitä opit ja mitkä asia yllättivät sinut?

- Tässä itseasiassa oli itselleni monta uutta asiaa. Uudet työkalut joita hyödynsin tehtävässä olivat aikalailla suoraviivaisia mutta tehokkaita. Ei siinä muuta paljon tietoa tarvinnut kun pystyi vaan komentoriviltä heti alkaa suorittamaan.
- Ehkä eniten itseäni yllättävin osuus oli kuinka paljon informaatiota tuolta sai pelkästään noilla annetuilla työkaluilla. Hieman jopa pelottavaakin jo. Ainakin itselleni nämä tehtävät opettivat jo todella paljon. Se vielä että olivat labrasta vasta ensimmäiset neljä tehtävää, niin hieman pelottaa mitä muuta oppii noista vaikeammista tehtävistä.
- Jatkan ehdottomasti omalla ajallani näiden tehtävien tekoa. Tämä antoi kivan pohjustuksen aircrack hommille ja on todella kiinnostava!

## c) Miten suhtautumisesi WLANin turvallisuuteen muuttui sen jälkeen kun teit harjoitukset?
- Rehellisesti hieman jopa pelottaa. Tässä huomasi, että muutamalla perus työkalulla komentoriviltä sai jo paljon tietoa irti ja vieläpä ettei ollut verkossa yhteydessä. Joten hyvä ainakin nyt käydä varmistamassa oma WLAN turvallisuus ohjelmistopäivityksillä yms. viimeistään tämän tehtävän jälkeen. Olen kuitenkin sen verran pitänyt huolta, että esim: laitteistot verkkopuolella pysyisi kodissa aika ajantasalla. Ettei vanhoja reititinä käytettäisiin vaan juuri just esim. Wi-Fi 7 standard tai vastaavaa. 


# lähteet
- https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/#01-what-is-the-channel-that-the-wifi-global-access-point-ap-is-currently-using / Wifichallenge walkthrough
- https://lab.wifichallenge.com/challenges - wifichallenges
- https://www.aircrack-ng.org/doku.php?id=airmon-ng - airmon-ng komento guide
- https://www.aircrack-ng.org/doku.php?id=airodump-ng - airodump-ng komento guide
- https://www.aircrack-ng.org/doku.php?id=tutorial - aircract tutorials & guide
