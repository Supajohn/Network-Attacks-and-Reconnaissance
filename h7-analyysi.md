# h7 Analyysi

## x) Luntti. Tee tiivistelmä, "cheatsheet" kurssin alueesta.

## 1. Radioliikenne WebSDR

WebSDR : vastaanota ja kuuntele eri radiotaajuuksia selaimella. AM/FM/LSB hyödynnettynä valitaan signaaliin sopivin vastaanottotapa. Eli AM = amplitudimodulaatio, FM = taajuusmodulaatio, LSB = alempi sivukaista (heikot signaalit, amatööriradio).


## 2. Verkkoliikenne ja Wireshark

Verkkotietojen tarkastelu komentoja Linuxissa:
   
Komento - Tarkoitus

ip link - Näyttää verkkoliitännät
ip addr - Näyttää IP ja MAC osoitteet 
ip route - Näyttää reititystaulun 

Wireshark on siis verkkoliikenteen analysointityökalu, jolla voi kaapata ja tutkia verkossa kulkevia paketteja.

- Kaappaa verkkoliikennettä valitsemaltasi verkkoliitännästä, eli eth0, wlan0 tai enp1s0
Aloita liikenteen sieppaus sinisestä kuvaruudusta.
Luo verkkoliikennettä, esim. avaamalla verkkosivu.
Pysäytä kaappaus ja tutki paketteja.

- Eri filttereillä eri liikennettä :
arp - ARP-liikenne 
icmp - ICMP-liikenne 
tcp - TCP-liikenne 
udp - UDP-liikenne dns
DNS - liikenne
tls - TLS-liikenne

## 3. Radiosignaalien analysointia, rtl_433 ja URH

- rtl_433 = Vastaanota ja tunnista radiolaitteiden lähettämiä signaaleja
- URH = Universal Radio Hacker, analysoi ja demoduloi radiosignaaleja
- ASK = Amplitude Shift Keying, tieto välitetään muuttamalla signaalin amplituudia
- OOK = On-Off Keying, ASK:n muoto, jossa signaali on joko päällä tai pois päältä
- Raaka bitit = Signaalista muodostettu bittijono

Signaalin analysoinnin vaiheita:
1. Vastaanota signaali
2. Vie signaali URH:iin
3. Tarkastele signaalin rakennetta
4. Demoduloi signaali
5. Tutki raaka bittijonoa

## 4. RFID ja NFC

- RFID on radiotaajuuksiin perustuva tunnistustekniikka, jolla voi tunnistaa ja lukea tunnisteita langattomasti.
- NFC on lyhyen kantaman langaton tiedonsiirtotekniikka. NFC on siis RFID:n alaluokka. RFID ja NFC on käytössä mm: Maksukortit, kulkukortit, eri avaimet.
- RFID ja NFC liittyy tietoturvariskejä kuten tunnisteen luvaton lukeminen ja tietojen kopiointi 
- Suojauskeinoja on kuten : vahva salaus, kaksisuuntainen tunnistautuminen, käyttöoikeuksien hallinta.
- Tärkein komentorakenne on **APDU**.  Eli APDU on älykorttien ja lukijalaitteiden välistä tiedonsiirtoa varten käytettävä komentorakenne. Sen eri kentät ovat esim.
````
CLA = Komennon luokka
INS = Suoritettava komento
P1 = Parametri 1
P2 = Parametri 2
Lc = Lähetettävän datan pituus
Data = Lähetettävä tieto
Le = Odotetun vastauksen pituus
````
Vastaus APDU voi sisältää palautettua dataa ja kaksi tilakoodia:  
**SW1** = vastauksen ensimmäinen tilakooditavu.
**SW2** = Vastauksen toinen tilakooditavu.

## 5.  ARP, ICMP ja TCP hyökkäyksiä

**ARP poisoning**
- ARP selvittää IP-osoitetta vastaavan MAC-osoitteen. ARP poisoningissa vääristetään väärennetyillä ARP-viesteillä laitteen ARP-välimuistia. Liikennettä voidaan ohjata hyökkääjän koneelle. Wiresharkissa pystyy tarkastella epäilyttäviä ARP-vastauksia sekä IP ja MAC osoitteiden vastaavuuksia.

**ICMP spoofing**
- ICMP-paketteihin voidaan väärentää lähde IP-osoite. Vastaanottaja voi luulla, että paketti tulee toiselta laitteelta. Voi olla osana esim. liikenteen väärentämisessä tai palvelunestohyökkäyksessä.

**TCP Session Hijacking** eli hyökkääjä yrittää kaapata olemassa olevan TCP-yhteyden.
- Pyritään selvittämään yhteyden TCP SEQ ja ACK numerot. Väärennettyjä TCP paketteja voidaan yrittää syöttää olemassa olevaan yhteyteen. Vahva salaus ja oikeanlainen verkkoturvallisuus vaikeuttaa hyökkäystä

**TCP SYN flood** eli palvelunestohyökkäys, jossa hyödynnetään TCP-yhteyden muodostamista
- Hyökkääjä lähettää suuren määrän SYN-pyyntöjä. Palvelin vastaa SYN-ACK paketeilla, mutta hyökkääjä ei viimeistele yhteyden muodostamista ACK paketilla. Palvelimelle jää puoliavoimia yhteyksiäOikeat käyttäjät eivät välttämättä saa yhteyttä, koska palvelimen resurssit tai yhteysjonot ovat täynnä.


## 6. WiFi  

- WifiChallenges hyödyntämiäni komentoja.
````
airmon-ng = Käynnistää WLAN-verkkokortin monitorointitilan
airodump-ng = Tarkkailee langattomia verkkoja ja liikennettä
mdk4 = Testaa WLAN-verkkoa ja lähettää erilaisia kehyksiä
hping3 = generoi paketteja jotka voi lähettää kohde palvelimelle
````
Sitten vielä käytännön termejä wifistä :
BSSID = Tukiaseman MAC-osoite.
ESSID = Langattoman verkon nimi.
Channel = Kanava, jolla WLAN toimii.
Hidden SSID = Verkon nimeä ei näy tavallisissa beacon viesteissä.

## a) Analysoi signaali. Etsi verkosta, tuota tai nauhoita esimerkkisignaali.

- Katselin hieman wiresharkin Sample osiota josta löysin signaalin jota analysoida. Löysin tällaisen FTP tiedoston wiresharkiin analysoitavaksi.

<img width="560" height="43" alt="image" src="https://github.com/user-attachments/assets/9116db12-1305-49d5-9037-2555987ef2bb" />

- Lataan tiedoston ja avaan sen wiresharkilla, että pääsen analysoimaan paketteja.

<img width="1532" height="866" alt="image" src="https://github.com/user-attachments/assets/cc8758c5-5820-4e82-864d-37fe45ca6baf" />

- Wiresharkin saatuani auki, käyn lävitse ja laitoin filtteriksi FTP. Koitin myös FTP-data filtteriä mutta se ei antanut tuloksia.
- Simppelisti siis kuvasta pystyy päättelemään, että se on anonyymi istunto ja kohde palvelimen osoite on "6bone.informatik.uni-leipzig.de".
- FTP on siis salaamaton protokolla. Tästä syystäkin kuvasta näkee siis selkokielinä kirjautuminen ja komennot. Tämä on siis tietoturvariski.
- Sitten vielä Follow - TCP Stream näytti koko keskustelun yhtenä luettavana tekstinä.

## Lähteet

- Tehtävänanto - https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/
- Esimerkki Sample - https://wiki.wireshark.org/SampleCaptures
- FTP tietoja - https://www.geeksforgeeks.org/computer-networks/file-transfer-protocol-ftp-in-application-layer/
- Wiresharkin käytön guide - https://www.youtube.com/watch?v=NdTu3bDTBbo
