# Tietokoneeni esittely: Laitteisto, Arch Linux, KDE Plasma ja omat projektit

Tervetuloa kattavaan dokumentaatioon työympäristöstäni ja kaikista projekteistani! Tänne on koottu kaikki yksityiskohdat: Fujitsu-kannettavani prosessorin ja SSD-levyn tarkoista laitteistotiedoista aina Arch Linuxin asetuksiin, KDE Plasma -työpöytäympäristöön ja suunnitelmiin siirtyä matalan tason käyttöjärjestelmiin, kuten Plan 9.

## 1. Laitteisto: Fujitsu Lifebook A512

Ensisijaisena työkalunani toimii legendaarinen **Fujitsu Lifebook A512** -kannettava. Tämä on kestävä ja luotettava laite, joka oikein säädettynä kukistaa monet nykyiset budjettiluokan toimistokoneet.

### Laitteiston tarkat tiedot:

* **Suoritin (CPU):** Intel(R) Core(TM) i3-3110M taajuudella 2.40 GHz. Tämä on kaksiytiminen prosessori Hyper-Threading-tuella (yhteensä 4 loogista säiettä), joka perustuu Ivy Bridge -arkkitehtuuriin. Suoritin hoitaa arkiaskareet, kääntämisen ja terminaalityöt erinomaisesti.

* **Keskusmuisti (RAM):** Laitteessa on **16 Gt** RAM-muistia. Vanhemmalle kannettavalle tämä on valtava määrä, jonka ansiosta raskaat ympäristöt, virtuaalikoneet ja lukuisat selainvälilehdet pyörivät ilman mitään takkuilua. Järjestelmä tunnistaa noin 15.5 Gt käyttökelpoista muistia.

* **Tallennustila (SSD):** Nopea **Kingston SKC600256G** -solid-state-levy, jonka kapasiteetti on **239 Gt**. Se varmistaa käyttöjärjestelmän salamannopean käynnistymisen, ohjelmien avautumisen ja tiedostojärjestelmän sulavuuden Kingstonin SSD-levyllä.

* **Näytönohjain (GPU):** Integroitu **Intel HD Graphics 4000** dynaamisella taajuudella 1.00 GHz asti. Modernit grafiikkastakit ja Wayland tukevat sitä täydellisesti.

* **Verkkoyhteydet:** Langallinen **Realtek PCIe GbE Family Controller** (Ethernet), joka tarjoaa vakaan ja nopean verkkoyhteyden.

## 2. Ohjelmistoympäristö: Arch Linux ja KDE Plasma

Käyttöjärjestelmäkseni valitsin **Arch Linuxin** – se on jakelu niille, jotka haluavat täyden hallinnan laitteistostaan, koota järjestelmänsä itse eivätkä siedä mitään ylimääräistä turhaa tauhkaa.

### Ohjelmiston kokoonpanon tiedot:

* **Linux-ydin:** Käytössä on vakaa ja hyväksi todettu `Linux 6.18.53-1-lts` -ydin. Tämä takaa erinomaisen yhteensopivuuden Fujitsun laitteiston kanssa sekä maksimaalisen vakauden ilman yllättäviä ongelmia päivitysten yhteydessä.

* **Työpöytäympäristö (DE):** **KDE Plasma 6.7.5**. Moderni, kaunis ja uskomattoman monipuolisesti muokattava työpöytäympäristö, joka kuluttaa vähän resursseja mutta tarjoaa maksimaaliset ominaisuudet.

* **Ikkunointien hallinta (WM):** **KWin**, joka pyörii **Wayland**-näyttöpalvelinprotokollan päällä. Se tarjoaa sulavat animaatiot, täydellisen fonttien terävyyden ja modernin lähestymistavan grafiikan yhdistämiseen.

* **Komentorivitulkki (Shell):** **fish** (Friendly Interactive Shell). Korvaa perinteisen bashin älykkään komentojen autotäydennyksen, hyödyllisen syntaksivirheiden korostuksen ja päivittäisen terminaalityöskentelyn mukavuuden ansiosta.

* **Pääte-ulaattori (Terminal):** **kitty** versio 0.48.2 – nopea ja kevyt pääte, jossa on laitteistokiihdytetty grafiikkasuorittimen renderöinti.

* **Tiedostojärjestelmä:** Moderni ja luotettava **btrfs**-tiedostojärjestelmä, joka tukee tilannevedoksia (snapshots), pakkausta lennosta ja tehokasta levytilan hallintaa Kingstonin SSD-levyllä.

## 3. Projektit, muokkaukset ja kustomointi

Arch Linux -ympäristön virittelyn lisäksi harrastan aktiivisesti matalan tason laitteistomuokkauksia, konsoleita ja vanhoja laitteita:

* **Apple ja Legacy iOS Kit:** Vanhojen Apple-laitteiden ohjelmistoversion alennukset (downgrade). Loistavana esimerkkinä onnistunut iPad Airin (Wi-Fi) pudottaminen iOS 10 -versioon Legacy iOS Kit -työkalun avulla.

* **Oman Cydia-repositorion kehitys:** Luon ja ylläpidän omaa säätöjen ja kustomointien repositoriota jailbreakatuille iOS-laitteille.

* **Pelikonsolien muokkaukset:**

  * **PlayStation 2:** Kotitekoisten ohjelmien (homebrew) käynnistyksen asennus **FunTuna**-menetelmällä.

  * **Xbox 360:** Muokkaukset ja kustomointi **BadAvatar**-ohjelman kautta.

* **Verkkosivujen kehitys:** Olen luonut `fuck-up-your-chromebook.github.io/fuyCB`-verkkosivuston, joka on omistettu Chromebookien kustomoinnille ja uusiokäytölle.

* **Syvemmät järjestelmäsuunnitelmat:** Tutkin mahdollisuutta siirtyä pois perinteisistä raskaista järjestelmistä kohti kokeellisia ja akateemisia ratkaisuja – erityisesti yksityiskohtaista tutkimusta ja valmistelua **Plan 9 from Bell Labs** -käyttöjärjestelmän asentamiseksi Fujitsu Lifebook -kannettavalleni yhdessä kunnollisen, ihmisen luettavissa olevan dokumentaation kanssa viime vuosisadan arkaisten ohjeiden sijaan.