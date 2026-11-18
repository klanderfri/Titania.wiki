## Vridkoppling för propelleraxel
Även om det är möjligt att koppla ihop motor och propelleraxel utan några märkbara skevheter så är det omöjligt att få linjeringen helt perfekt. För att undvika felaktiga vridningar till följd av operfekt linjering och motorvibrationer behövs en vridkoppling som tar upp felmarginalerna mellan motor och propelleraxel.
* https://www.centerline.se/axelsystem/kopplingar/rd/rd-flexibel-koppling-typ-2-for-100-mm-yanmar-flans.html

## Digitalisering av motorsensorer
För konvertering av motorgivarnas (vattentemperatur, oljetryck) analoga värden till NMEA-signaler som kan avläsas av och visas på plotterskärmen.
* https://www.albacombi.com/

## AIS - DIY
AIS behövs för att kunna se, och bli sedd av, andra båtars navigationssystem. Färdiga lösningar finns från de stora tillverkarna, men är ofta dyra. En open-source-lösning är billigare att köpa in och ger större frihet kring användning och konfiguration, men kräver mer arbete för att fungera.
* https://www.youtube.com/watch?v=PCKWElaCTPg
* https://openplotter.readthedocs.io/latest/

### MAIANA AIS Transponder
* https://shop.openmarine.net/home/15-maiana-ais-base-kit.html
* https://open-boat-projects.org/en/diy-ais-klasse-b-empfaenger-sende/
* https://openplotter.readthedocs.io/latest/maiana/maiana_app.html

### MacArthur HAT
* https://shop.openmarine.net/home/23-macarthur-hat.html 
* https://openmarine.net/macarthur-hat
* https://macarthur-hat-documentation.readthedocs.io/en/latest/

### dAISy HAT
* https://shop.openmarine.net/home/14-daisy-hat-ais-receiver.html
* https://openplotter.readthedocs.io/latest/serial/connectingdAISy.html

## AIS - Färdiga system

### ONWA AIS Transponder
Klass B+ transponder, kräver tillköp av antenner.
* https://www.marinwebben.se/ais/sotdma/onwa-ks-200a-ais-transponder

### Matsutec AIS Transponder
* http://www.matsutec.cn/Matsutec-HP-528A-4-3-inch-Color-LCD-Chart-Plotter-Built-in-Class-B-AIS-Transponder-Combo-High-Sensit

## Båtanpassad dator
En dator med båtspecifik programvara förinstallerad i hårdvara anpassad för inkoppling till NMEA-nätverk.
* https://shop.hatlabs.fi/products/halpi2-computer?variant=51691471896907

### 12-volts pekskärm
För att kunna använda datorn behövs en HDMI-kompatibel skärm som kan köras på 12-voltssytemet.
* 15,6 tum - https://www.aliexpress.com/item/1005006165971254.html
* 13,3 tum - https://www.aliexpress.com/item/1005006148104044.html
* med flera andra storlekar...

## Reservkraftsbrytare
En reservkraftsbrytare behövs för att skifta mellan landström och inverter-ström när eluttagen ska matas. Brytaren behöver ha två stabila lägen (ett för landström, ett för inverter) samt ett off-läge. Läget för invertern behöver ha 3 poler (nolla, fas, samt slutning av fjärraktivering av invertern så den kör igång när inverter-läget aktiveras) medan läget för landström behöver minst 2 (nolla och fas).
En brytare är nödvändig. Om inverterns uttag kopplas direkt till centralen kommer denna kabels han-kontakt att bli strömförande få landströmmen kopplas in, och vice-versa.
* https://www.tme.eu/se/details/gx1653p/kamstromstallare/lovato-electric/
* https://lastatungt.se/stromforsorjning/inverter-omformare/prioriteringsrela-skanbatt-3600va-us-16?gad_source=1

## Uppgradering av utseende
För att ge Titania ett trevligare utseende, och få henne att skilja sig från "generic sailboat" är planen att successivt framöver uppgradera henne till att ha svart botten och gröna fribord med guld/gult som snobblinjer. Däcket kan beläggas med flexiteak, och när seglerna behöver bytas bör de ersättas med segel i svart material.

Bilder för inspiration finns nedan.

<img width="448" alt="AI-enhanced bild på Titania på Göta kanal till att ha svart botten, gröna fribord, snobblinje i guld, och teak-däck." src="https://github.com/user-attachments/assets/a4c09733-9462-400e-bf25-527e22551ab4" />
<img width="448" alt="AI-enhanced bild på Titania på Göta kanal till att ha svart botten, gröna fribord, snobblinje i guld, och teak-däck." src="https://github.com/user-attachments/assets/a9dd85d3-43b3-4325-a00f-0bf7e4197e6c" />
<img width="448" alt="AI-generad bild på seglande segelbåt med svart botten, gröna fribord, snobblinje i guld, teak-däck, och svarta segel." src="https://github.com/user-attachments/assets/88a1f548-8720-456f-8496-41e666b2de8d" />

## Solcellsinstallation
2026-03-08 13:03 skrev Erik följande på Facebook Messenger:

> En sak vi kan titta på senare är att designa om Titanias batterisystem och solpaneler "on a budget" för mer kapacitet, jag tittar ju på att byta på 12v sidan till ett litet LTO startbatteri med en förbrukningsbank 12v LiFePO4 och DC-DC laddning mellan start & förbrukning (men jag slänger också in en 48V förbrukningsbank samt en separat 12V LTO bank för bogpropellern) på Wind Lady. 

> Jag kommer I och med det troligen ha både en MPPT regulator för solpanel och ett par solpaneler över, en fet 12v inverter, eventuellt en liten 230v laddare för startbatteri osv (ey yo, bästa pris, bara för dig kompis! 😁) och jag har dessutom hittat vad som verkar vara en bra budgetvariant på bidirectional DC-DC laddare från RCNUN I Kina att sätta mellan start och förbrukning samt en leverantör av budget LTO celler.

> Gör man då en liknande operation på Titania med att separera bankerna och stoppa in ett rejält lifepo4 förbrukningsbatteri samt ett LTO startbatteri med dc-dc laddare emellan, men behåller allt på 12v, så går det tex att få ett färdigt marint 12V/628Ah batteri från Nkon I Nederländerna för runt 8k+frakt om du kan lyckas hitta plats för det, tex längst in i arbetspiken längs väggen, (Width: 640 mm, Depth: 245 mm, Height: 220 mm), och då kan man behålla befintlig laddare och elsystem i övrigt. Det går också att få tag på slim-batterier från Kina som vi pratade om som går sätta på vägg eller i fack under golv, men de blir dyrare per kwh. 

> Jag tror tex mina nuvarande solpaneler från Wind Lady skulle gå att sätta på såna här fästen och sätta en på varje sida på utsidan av pushpit på Titania. Visst, man kommer få fälla ner dom i en del hamnar, när man ska köra göta kanal och slussa osv, men det är nog absolut lägst arbetsinsats och relativt låg kostnad för att få på 2x150w, även om man I längden hellre nog vill ha båge: https://erlandsonsbrygga.se/noa-solpanelhallare-justerbar/

> Ett annat alternativ för batterier är att behålla ett av dina nuvarande Winston lithiumbatterier som startbatteri eftersom det bevisligen fungerar som start i stället för att byta till LTO, och stoppa in separat förbrukningsbatteri, då sparar man ett par tusenlappar.

> En fördel det ger att separera är att man inte kan dra ur startbatteri med förbrukning på 12v sidan, och de moderna lithiumbatterierna har dessutom vettiga skyddskretsar som stänger av innan du skadar batterierna genom att gå för lågt, vilket dina nuvarande inte har. (plus att du säkert får ut över 6ggr  mer energi ur ett sånt förbrukningsbatteri, så mycket mindre batteriångest) 

> Helt separat från det så har jag råkat felköpa en grej som ska skydda batterierna och slå av vid låg spänning som inte går ställa på rätt spänning för mitt bogpropellerbatteri... Men det skulle vara helt rätt som skydd för dina nuvarande batterier. 😅

> <img width="521" height="539" alt="image" src="https://github.com/user-attachments/assets/4d63cb1c-4cc3-497d-b2f1-b1317f78e2f7" />

> Det LTO startbatteri jag funderar på att sätta in är bara typ 12x15x15cm stort och väger under 4kg, men kan leverera 600A under kort tid (bara 20Ah kapacitet dock, så I teorin tomt på 2min om man skulle maxa det, I praktiken så bör man dock inte tömma det snabbare än 6min för att vara inom spec för cellerna, 600A är bara för tidsperioder "sekunder") 😁

> Förvisso mått utan plastlåda runt, blir lite större i praktiken

> <img width="448" alt="image" src="https://github.com/user-attachments/assets/9bfeb5ad-f8dd-4b8d-97b5-f63084f4a8a7" />

> Är 6st såna celler

> 22x115x105mm per cell, utan anslutningsterminalerna

## Multifunktionsblandare till köket
I köket finns idag en kran för sötvatten, och en kran för sjövatten. Båda kranarna har blandare för varmt och kallt vatten. Vid renovering av köket bör dessa två separata kranar ersättas med en multi-funktionskran som har stöd för både sötvatten och sjövatten i separata kanaler.  
[CREA 3-vägs vattenkran kök med dusch, 360° vridbar kökskran](https://www.amazon.se/dp/B0CYWH9NG5?ref=cm_sw_r_cso_cp_apan_dp_AH77G1Q1DDPMNH6PB9GD&ref_=cm_sw_r_cso_cp_apan_dp_AH77G1Q1DDPMNH6PB9GD&social_share=cm_sw_r_cso_cp_apan_dp_AH77G1Q1DDPMNH6PB9GD&th=1)

## Skyddsmask
För att mer bekvämt kunna arbeta med slipning, epoxy-hantering, och andra gas- och partikel-osanitära arbeten vore en helmask mer lämplig än som nu kombinera en halvmask med skyddsglasögon då de tillsammans inte passar bra.
* [Helmask](https://www.amazon.de/-/en/3M-Reusable-Medium-safety-certified/dp/B00FYNN6NQ/)
* Gasfilter
* Partikelfilter
* [Visirskyddsfilm](https://www.amazon.de/-/en/SZONEE-Removable-Covers-Compatible-Protection/dp/B0DFLVWZZZ/?th=1)

## Brandskydd
För att bättre skydda båten mot bränder vore det bra med [passiva släckningsstickers](https://ferosticker.com/products/ferosticker-f01?variant=55654111248767) i
* Motorrummet
* Elcentralen

## Sjökort
För översikt över tryckta sjökort
 * [Nautic Center](https://www.nautic-center.se/sv-se/shop/yrke/sjokort/british-admirality-ga110) 🇸🇪
 * [Bookharbour](https://www.bookharbour.com/chart-selector) 🇬🇧
 * [Maryland Nautical](https://mdnautical.com/233-british-admiralty) 🇺🇸

För drömmar och planerande
 * [Norra Färöarna](https://www.nautic-center.se/sv-se/shop/faero-islands-northern-part-ba3567)
 * [Södra Färöarna](https://www.nautic-center.se/sv-se/shop/faero-islands-southern-part-ba3568)
 * [Västra Island](https://mdnautical.com/c-scotland-adjacent-islands-iceland/8515-british-admiralty-nautical-chart-2733-dyrholaey-to-snaefellsjokull.html)
 * [Nordatlanten](https://www.bookharbour.com/admiralty-chart-4011-north-atlantic-ocean-northern-part)

## Angöringsbelysning
För att bättre se vid angöring och trång navigation i mörkret kan man installera en kraftig strålkastare i masttoppen. Man skulle då kunna rikta den så att den lyser upp några båtlängder framåt utan att seglet blir upplyst.

För att belysningen inte ska bli för snäv behöver man ett spridningsfilter som man sätter mellan strålkastaren och ett klart stenskottsskydd.

* [Strålkastare - Purelux 770](https://www.valostore.se/sv/produkt/extraljus_purelux_770_white) 
* [Spridningsfilter - Opti-Sculpt](https://emea.rosco.com/en/product/opti-sculpt) 
* [Stenskottsskydd - Purelux 770 ](https://www.valostore.se/sv/produkt/stenskottsskydd_purelux_770/HS21355-18074) 

## Ny rattbeklädnad
[Fyrflätat rep](https://www.facebook.com/reel/1704958997586973/)

## Intern belysning
För att göra båtens interna utrymmen ljusare skulle man kunna installera ljus-LED-lister ovanför pentryt, [aluminiumprofil med diffust ljus](https://www.bauhaus.se/aluminiumprofil-direct-signs-led-slim-2m-svart), och längst taket längst in mot skrovet vid sofforna i salongen, [aluminiumprofil med 45° vinkel riktad mot väggen](https://www.bauhaus.se/aluminiumprofil-direct-signs-led-45-svart-1m). Dessa kan sedan monteras tillsammans med en [varmvit LED-slinga](https://ledmegastore.se/enfargad-cob-led-strips-12v/29711-5m-10w-m-freecut-cob-varmvit-led-strip-12v-dc-inget-klippavstand.html).

## Övervintring i vattnet
För att slippa masta av och på varje år skulle ett alternativ kunna vara att låta Titania ligga kvar i vattnet över vintern. För att kunna göra det behövs ett kit som håller vattnet öppet runt skrovet. I sin grund behövs
* 2 st [väderskyddade luftpumpar](https://www.dammbutiken.se/luftpump-hap-200-vaderskyddad) y⌀19mm
* 21 meter [perforerad luftslang](https://www.dammbutiken.se/sjunkande-perforerad-luftslang-13-20mm) i⌀13mm.

Längden slang kan beräknas utifrån att Titanias vattenlinje är 9,4 meter och att slangen behöver ligga ut en bit från skrovet. Således 9,4 * 2 + 2 = 20,8 ≈ 21 meter. Därefter behöver båda ändarna kopplas ihop med en T-koppling till en slinga. Den kvarvarande kopplingen kan sedan med slang anslutas till pumparna. Pumparna i sin tur behöver kopplas ihop med ytterligare en T-koppling så att båda matar matarslangen.

### Kopplingsschema för pumpar LÅNGT IFRÅN luftningsslingan
I den här konfigurationen har man en tryckslang som separerar pumpar från luftningsslingan. Man kan därmed placera pumparna på godtyckligt avstånd till båten. Här behövs även

* [Tryckslang](https://www.dammbutiken.se/svart-kraftig-19mm-slang) i⌀19mm lång nog för matning mellan pumpar och luftningsslinga.
* 1st [Reduceringskoppling](https://www.dammbutiken.se/slangkoppling-reducering-19-13mm) y⌀19-13mm mellan tryckslang och luftningsslinga
* 1st [T-slangkoppling](https://www.dammbutiken.se/slangkoppling-t-20-mm) y⌀20mm
* 1st [T-slangkoppling](https://www.dammbutiken.se/slangkoppling-t-13-mm) y⌀13mm
* 10st [Slangklämmor](https://www.biltema.se/bil---mc/bilreservdelar/kylsystem/slangklammor/slangklamma-rostfri-19-24-mm-2-st-2000058946) i⌀19-24mm

```mermaid
flowchart LR
    P1[Pump A]
    P2[Pump B]
    R["Reduceringskoppling<br>y⌀19->13mm"]
    T1["T-koppling<br>y⌀20mm"]
    T2["T-koppling<br>y⌀13mm"]
    L((Perforerad slang<br>kring båt))
    P1 -->|"Tryckslang<br>i⌀19mm"| T1
    P2 -->|"Tryckslang<br>i⌀19mm"| T1
    T1 -->|"Tryckslang<br>i⌀19mm"| R
    R -->|"Perforerad luftslang<br>i⌀13mm"| T2
    T2 --> L
    T2 --> L
```

### Kopplingsschema för pumpar NÄRA luftningsslingan
I den här konfigurationen behöver luftningsslingan korsa sig själv under vattnet. Detta bår man kunna åstakomma genom att sätta en pump på styrbords sida i aktern, dra slangen under aktern till babordssidan, runt hela båten, och slutligen upp till den andra pumpen som man sätter på barbordssidan. Här behövs även

* [Tryckslang](https://www.dammbutiken.se/svart-kraftig-19mm-slang) i⌀19mm lång nog för att nå från däck till luftningsslingan under vattnet.
* 2st [Reduceringskopplingar](https://www.dammbutiken.se/slangkoppling-reducering-19-13mm) y⌀19-13mm mellan tryckslang och luftningsslinga
* 6st [Slangklämmor](https://www.biltema.se/bil---mc/bilreservdelar/kylsystem/slangklammor/slangklamma-rostfri-19-24-mm-2-st-2000058946) i⌀19-24mm

```mermaid
flowchart LR
    P1[Pump A]
    P2[Pump B]
    R1["Reduceringskoppling<br>y⌀19->13mm"]
    R2["Reduceringskoppling<br>y⌀19->13mm"]
    L((Perforerad slang<br>kring båt))

    P1 -->|"Tryckslang<br>i⌀19mm"| R1
    P2 -->|"Tryckslang<br>i⌀19mm"| R2
    R1 --> L
    R2 --> L
```
## Elmätare
För att stilla nyfikenheten kring hur mycket landström Titania drar kan man köpa in en [elmätare 1-fas Carlo Gavazzi EM111-S1 Modbus MID](https://www.energibutiken.se/sv/elmatare/486-elmatare-1-fas-carlo-gavazzi-em111-s1-modbus-EM111DINAV81XS1PFB-8030956069440.html). Dess RS485 Modbus-port kan sedan kopplas in till ett Victron-nätverk via en Victron Cerbo. Enligt ChatGPT behöver man då en [USB-to-RS485 adapter](https://www.moory.se/p/victron-rs485-to-usb-interface-5m/).
