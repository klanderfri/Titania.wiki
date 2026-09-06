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

### Dosa 801
Plats: Babordsväggen i teknikrummet, bredvid router, autopilot, och el-uttag.  
System: 12v  

| Kabel   | Ledare   | Kommer från            | Benämning |
| ------- | -------- | ---------------------- | --------- |
| N/A     | Röd      | Brytarpanel            | BEL AKTER |
| N/A     | Svart    | Batteriernas minus-pol |           |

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

#### Inuti autopilotens huvudenhet i teknikrummet
Typ: Flatsäkring MINI, 10A.

#### I strömförsörjningskabeln till NMEA-nätverket vid batterierna
Typ: Rund glas-säkring.

## 230V (landström)
Titania har landströmsintag i fören. Intaget är sammankopplat med elskåpet via en huvudkabel som är dragen längst taklisten på styrbords sida. Elskåpet sitter på skottet längst akterut i akterpiken. Till elskåpet är följande komponenter inkopplade:
* Batteriladdare (akterpiken)
* Eluttag (se tabell nedan)

Grupp | Antal | Platser | Notering 
--- | --- | --- | --- 
Akterpiken | 1 uttag | akter om dörren in till akterhytten | 
Sittbrunnen | 1 uttag | på styrbordssätets framkant | har endast 1 faktiskt uttag
Akterhytten | 3 uttag | vid huvudändan, bedvid dörren, på garderoben | 
Pentry | 2 uttag | på väggen bakom nedgången, på aktre skottet | 
Navbordet | 1 uttag | på aktre skottet | ihopkopplat med uttaget på toaletten 
Toaletten | 1 uttag | på främre skottet | ihopkopplat med uttaget på navbordet 
Salongen | 2 uttag | ett på vardera sida på främre skottet | ihopkopplade med uttagen i förhytten 
Förhytten | 2 uttag | ett på vardera garderob | ihopkopplade med uttagen i salongen 

### Intag
Landströmen kan i dagsläget bara matas från uttaget i fören.<br />
<img src="https://user-images.githubusercontent.com/25903995/235706112-406f35ce-1f95-40b0-9986-a771a2c88e44.jpg" title="Intag för landström." width="448">

I framtiden är tanken att landströmen enkelt ska kunna kopplas om till invertern som drivs från batterierna.