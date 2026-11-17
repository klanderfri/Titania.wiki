## Dosor

| Grupp | Benämning         | 
| ----- | ----------------- | 
| 1xx   | Förhytten         | 
| 2xx   | Salongen          | 
| 3xx   | Navigationsbordet | 
| 4xx   | Pentryt           | 
| 5xx   | Motorrummet       | 
| 6xx   | Akterhytten       | 
| 7xx   | Toaletten         | 
| 8xx   | Teknikrummet      | 
| 9xx   | Akterstuven       | 

### Dosa 101
Plats: Stora stuvfacket i för-hytten.  
System: 12v  

| Kabel   | Ledare   | Kommer från | Benämning     |
| ------- | -------- | ----------- | ------------- |
| Magenta | Vit      | Brytarpanel | BEL DÄCK      |
| "       | Brun     | "           | BEL FÖR       |
| "       | Svart    | "           | LAN MOTOR     |
| "       | Gul/Grön | "           | Batteri-minus |

### Dosa 102
Plats: Styrbordsgarderoben i förhytten.  
System: 230v  
Matas från säkringen "Förhytt" i elcentralen.  
Matar el till uttagen i gruppen.  

### Dosa 103
Plats: Styrbordsgarderoben i förhytten.  
System: 12v  
Matas från dosa 101 (för belysning i fören) och från dosa 201 (för belysning i salong).  
Matar ström till lampan i förhyttens styrbordsgarderob och till salongens styrbordslampa förut.  

### Dosa 201
Plats: Främre struvfacket under soffan på styrbords sida.

| Kabel   | Ledare   | Kommer från | Benämning     |
| ------- | -------- | ----------- | ------------- |
| Blå     | Brun     | Brytarpanel | BEL SALONG    |
| "       | Blå      | "           | SOLCELL       |
| "       | Gul/Grön | "           | Batteri-minus |

### Dosa 601
Plats: Främre skottet under sängen i akterhytten.  
System: 12v  

| Kabel   | Ledare   | Kommer från            | Benämning |
| ------- | -------- | ---------------------- | --------- |
| N/A     | Vit      | Brytarpanel            | BEL AKTER |
| "       | Grön/Gul | Batteriernas minus-pol |           |

Dosan matar ström vidare till dosa 602.

Parallellkopplad med dosa 801.

### Dosa 602
Plats: Aktre skottet i garderoben i akterhytten.  
System: 12v  

| Kabel   | Ledare   | Kommer från | 
| ------- | -------- | ----------- | 
| N/A     | Röd      | Dosa 601    | 
| "       | Svart    | "           | 

Dosan matar ström till taklampan och babords lampa i akterhytten.

### Dosa 801
Plats: Babordsväggen i teknikrummet, bredvid router, autopilot, och el-uttag.  
System: 12v  

| Kabel   | Ledare   | Kommer från            | Benämning |
| ------- | -------- | ---------------------- | --------- |
| N/A     | Röd      | Brytarpanel            | BEL AKTER |
| N/A     | Svart    | Batteriernas minus-pol |           |

Dosan fördelar ström ut till 4 olika lampor akter om nedgången, det vill säga i
* Toaletten (taket)
* Teknikrummet (väggen)
* Akterhytten (2st på styrbordsskottet)

Parallellkopplad med dosa 601.

## 12V (båtel)
Båtelsystemet ligger på 12V med två litium-batterier, på vardera 60Ah, i grunden.

### Laddning
Batteribankens laddning kan hjälpligt utläsas utifrån dess spänning med hjälp av tabellen nedan.  
Tänk på att Litium-batterier, till skillnad från konventionella batterier, INTE har en rät linje.  
![LiFePO4-battery-charge-table](https://github.com/user-attachments/assets/84e4707f-3079-4165-978d-bb819dce99b6)

### Säkringar
Det finns säkringar placerade på flera ställen i båten.

#### Brytarpanelen vid navigationsbordet
Typ: 12v automatsäkringar.

#### Säkringsboxen vid batterierna
Typ: Bladsäkringar MIDI.

|                          |                          | 
| ------------------------ | ------------------------ | 
| 3A, USB-uttag styrpulpet | 1A, Teltonika-router     | 
| 5A, Kylvattenpump        | 25A, Solenoid startmotor | 
| 3A, Batteri-shunt        | 5A, Länspump             | 

#### Säkringspanelen vid batterierna
Typ: ANL-säkringar.

|                                    | 
| ---------------------------------- | 
| &lt;tom&gt;                        | 
| &lt;tom&gt;                        | 
| 50A, Inverter                      | 
| 300A, Huvudsäkring för batterierna | 


#### Aparater med egna säkringar
| Apparat        | Kapacitet | Typ               | Plats                                                          | 
| -------------- | --------- | ----------------- | -------------------------------------------------------------- | 
| VHF            | 10A       | Rund glas-säkring | Bakom stereon vid navigationsbordet.                           | 
| Autopilot      | 10A       | Flatsäkring MINI  | Inuti autopilotens huvudenhet i teknikrummet.                  | 
| NMEA-nätverk   |           | Rund glas-säkring | I strömförsörjningskabeln till NMEA-nätverket vid batterierna. | 
| MPPT-regulator | 20A       | Flatsäkring MIDI  | I främre stuvfacket under soffan på styrbords sida i salongen. | 

## 230V (landström)
Titania har landströmsintag i fören. Intaget är sammankopplat med elskåpet via en huvudkabel (3G2,5) som är dragen längst taklisten på styrbords sida. Elcentralen sitter på skottet längst akterut i teknikrummet. Systemet är avsäkrat dels med jordfelsbrytare, dels med två C16-säkringar (1 på fas, 1 på nolla). Varje undergrupp är avsäkrade med varsin C10-säkring. Beroende på båtens placering är jordplinten antingen kopplad till jord via landströmsintaget eller via propelleraxeln (växlas med brytare i elcentralen).

Till elcentralen är följande grupper inkopplade:
* Batteriladdare (akterpiken)
* Eluttag (se tabell nedan)

| Grupp        | Säkring   | Antal   | Platser                                      | Notering                             | 
| ------------ | --------- | ------- | -------------------------------------------- | ------------------------------------ | 
| Teknikrummet | Sjöpik    | 1 uttag | akter om dörren in till akterhytten          |                                      | 
| Sittbrunnen  | Sittbrunn | 1 uttag | på styrbordssätets framkant                  | har endast 1 faktiskt uttag          | 
| Akterhytten  | Akterhytt | 3 uttag | vid huvudändan, bedvid dörren, på garderoben |                                      | 
| Pentry       | Pentry    | 2 uttag | på väggen bakom nedgången, på aktre skottet  |                                      | 
| Navbordet    | Navbord   | 1 uttag | på aktre skottet                             | ihopkopplat med uttaget på toaletten | 
| Toaletten    | Navbord   | 1 uttag | på främre skottet                            | ihopkopplat med uttaget på navbordet | 
| Salongen     | Förhytt   | 2 uttag | ett på vardera sida på främre skottet        | ihopkopplade med uttagen i förhytten | 
| Förhytten    | Förhytt   | 2 uttag | ett på vardera garderob                      | ihopkopplade med uttagen i salongen  | 

### Intag
Landströmen kan i dagsläget bara matas från uttaget i fören.<br />
<img src="https://user-images.githubusercontent.com/25903995/235706112-406f35ce-1f95-40b0-9986-a771a2c88e44.jpg" title="Intag för landström." width="448">

I framtiden är tanken att landströmen enkelt ska kunna kopplas om till invertern som drivs från batterierna.

### Överspänningsskydd
I elcentralen finns ett överspänningsskydd installerat (efter huvudsäkringarna och jordfelsbrytare, före säkringarna för förbrukare). Spänningsmätaren är en [Novatek RN-119](https://novatek-electro.com/media/brander_product_attachmentscustom/r/n/rn-118-119_en_.pdf) med följande inställningar:

SU_ = 205v
SU- = 250v
ton = 300s
typ = <both upper and lower limit>

Mätaren triggar en kontaktor [Iskra IKA225-20]().
