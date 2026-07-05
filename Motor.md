Titanias motor är en Yanmar 2GM med ett Kanzaki KM2-A-backslag. Till motorn finns en (i alterstuven placerad) dieseltank på 35 liter.

## Manualer ##
* [Yanmar_1GM-10L_2GM-F-L_3GM-D-F-L_3HM-F-L.pdf](https://github.com/klanderfri/Titania/files/11592668/Yanmar_1GM-10L_2GM-F-L_3GM-D-F-L_3HM-F-L.pdf) (motor)
* [7990-16_martec_yanmar2gm_manual.pdf](https://github.com/klanderfri/Titania/files/11592667/7990-16_martec_yanmar2gm_manual.pdf) (kylsystem)

## Motor-placketter ##
<img src="https://user-images.githubusercontent.com/25903995/235639822-4eef6afb-c537-47ff-a272-11807c3f55d7.jpg" title="Informationsplackett på motorn." width="448">
<img src="https://user-images.githubusercontent.com/25903995/235639764-21b4a016-d831-4d83-9eee-749baaec98b6.jpg" title="Informationsplackett på backslaget." width="448">
<img src="https://github.com/klanderfri/Titania/assets/25903995/83e57b8d-ab49-4eb2-9b01-bf7494aff866" title="Informationsplackett på oljepumpen." width="448">
<img src="https://github.com/klanderfri/Titania/assets/25903995/deb277ef-2590-4535-950e-8146dbd47a72" title="Exportdekal på motorhusets baksida." width="448">

## Ritningar ##
<img src="https://github.com/user-attachments/assets/2787b95f-c3da-4738-9f53-d877dd4e30db" title="Överblicksritning på motorn och dess komponenter." width="448">
<img src="https://github.com/user-attachments/assets/caea6462-31ea-4d3a-9d4d-df5b59292e00" title="Sprängskiss över oljesmörjningssystemet." width="448">


## Kylsystem ##
Impellerhuset sitter nere till vänster på motorns framsida. Locket sitter på insidan, mot motorn till, så för att byta impeller behöver man lossa hela impellerhuset, se nedan.
### Byte av impeller ###
1. Stäng genomföringen i aktre babordshytten.
2. Lokalisera kopparrörsskarven mellan slangen från impellerhuset och slangen från genomföringen.
3. Koppla loss skarven.
4. Från impellerhuset går det en svart slang till kyllimpan framför motorn. Koppla loss slangen i änden i kyllimpan.
5. Impellerhuset är fastsatt i en platta som i sin tur sitter fast i motorn med två decimeterlånga skruvar. Lossa dom.
<img src="https://github.com/klanderfri/Titania/assets/25903995/5f76eff4-5a56-4003-ba2d-5c845a017f2a" title="Skruvar som fäster impellerhuset med motorn (steg 5)." width="448">

6. Impellern drivs av ett hjul som är kopplat till motoraxeln med en rem. Vrid impellerhuset så att du får loss hjulet från remmen.
7. Utför bytet av impellern.

Utför stegen ovan i omvänd ordning för att återmotera impellerhuset till motorn.

## Remmar ##
Kraftöverföring mellan motor, generator och impellerhus sker med två remmar av typerna
* [13AX 0760 Ref. AX29 730 LI](https://www.remlagret.se/products/ax29-tandad-klassisk-kilrem-optibelt-super-tx-m-s-13x730-li) (motor till generator)
* [X Z 16 10 x 410 LI](https://www.remlagret.se/products/z-16-klassisk-kilrem-10x410-li-swr) (motor till impellerhus)

<img src="https://github.com/klanderfri/Titania/assets/25903995/2168f148-183e-44b2-b4a7-a1f1652f88dd" title="Rem för kraftöverföring mellan motor och generator." width="448">
<img src="https://github.com/klanderfri/Titania/assets/25903995/866e5f8b-f7d8-4ca7-bbf9-f0d0e1268070" title="Rem för kraftöverföring mellan motor och impellerhus." width="448">

Remmen till impellerhuset gick sönder efter lite drygt tre år. Den sitter också väldigt tight. Frågan är om det är bättre med en [Z17-rem](https://www.remlagret.se/products/z17-swr-kilrem-10x423-li) istället för en Z16?

## Grovbränslefilter
Grovbränslefiltret hålls ihop med en skruv av typen 1/4"-20 UNC. Med Volvo Pentas filter behöver skruven vara 89mm lång (udda mått pga konvertering från inch).

Alla delar till filtret såsom det var vid båtköp:
<img src="https://github.com/klanderfri/Titania/assets/25903995/98bdfaed-1a16-4dac-a028-0f1d6839f75e" title="" width="448">
<img src="https://github.com/klanderfri/Titania/assets/25903995/9b3c65ff-ce77-4df3-9e90-cb4bb4eadf28" title="" width="448">

Filtret såsom monterat vid båtköp:
<img src="https://github.com/klanderfri/Titania/assets/25903995/db1e8c49-c983-4ed5-9ff1-03d8555c5c2c" title="" height="448">

## Motorsensorer
Motorn har tre öppningar för montering av sensorer. Vid byte av sensorer bör man sträva efter att ersätta sensorerna för olja och kylvatten med sensorer som mäter både temperatur och tryck.

### Kylvatten
I orginal är kylvattensensorn gängad enligt **3/8" 18 PT thread** (japansk version av brittisk standard), men kan ersättas med **3/8" 18 NPT** vilket är en amerikansk standard som i praktiken fungerar lika bra.

### Olja
Sensorn för oljan är gängad enligt **1/8" x 28 BSPP**, även kallad G06 eller G1/8".

### Varvtal
Vid montering ska varvtalssensorn vara gängad enligt **M18x1.5mm** och klara varvtal upp till 4000 RPM. Anledningen till denna varvtalsbegränsning är att motorn har en kontinuerlig marschfart på 3400 RPM, och toppfart (begränsad till 1 timmes körning) på 3600 RPM. En sensor på 3000 RPM kommer vara för lite, medan en sensor på 5000 RPM inte kommer att nyttja 28% av utrymmet.

## Motoruppgraderingar
### Troligen utan ombyggnad av motorkåpan
* **Yanmar 2GM20: 18hp**, Exakt samma storlek, direkt drop-in
* **Beta Marine 20: 20hp**, 5mm längre, motorfötter på samma bredd men inte i längsled. Möjligen lite djup oljesump (250mm under motorföttenas topp till skillnad från 175mm på 2GM, men finns med grund oljesump på 182mm)
* **Nanni N3.21: 19.6hp**, samma bas-motor som Beta Marine 20 och ~samma mått
* **Beta Marine 25: 25hp**, 27mm längre, motorfötter på samma bredd men inte i längsled. Möjligen lite djup oljesump (223mm under motorfötternas topp till skillnad från 175mm på 2GM, men finns med grund oljesump på 179mm)
* **Lombardini LDW1003M, 27hp**, fötterna på 410mm bredd i stället för 370, 

### Om man bygger om motorkåpan
* **Yanmar 3GM30: 27hp**, 722mm lång, så ~72mm längre, man får flytta ett par fötter framåt, men i övrigt drop-in.
* **Nanni N3.30: 29hp** 745mm lång, så ~95mm längre, fötterna på 410mm bredd i stället för 370mm, 221mm djup oljesump till skillnad från 175mm på 2GM).
* **Solé Diesel Mini-26: 25hp**, 723mm lång, så ~73mm längre, inte bredare, fötterna på 420mm bredd i stället för 370.
* **Craftsman CM3.27: 27hp**, 724mm lång, så ~74mm längre, fötterna på 430mm bredd i stället för 370mm, tror samma motor som Solé Mini-26 i grunden.
* **Vetus M3.28**, samma motor som CM3.27 och Solé Mini-26
* **Solé Diesel Mini-29: 27hp**, 710mm lång, så ~60mm längre, inte bredare, fötterna på 420mm bredd i stället för 370.
* **Vetus M3.29, 27hp**, 713mm lång, så ~63mm längre, fötterna på 430mm bredd i ställlet för 370mm, samma motor som Solé Mini-29 i grunden.
* **Solé Diesel Mini-33: 31.4hp**, 731mm lång, så ~81mm längre och 20mm bredare, fötterna sitter på 460mm bredd i stället för 370. Även aningen högre. 