# Verkefni 1 VESM (10%)
### Tími 1
* í verkefni 1 kynnti ég mér raspberry pi.
* síðan setti ég stýrikerfið inná SD kortið svo raspberry pi-ið virki. þetta gerði ég ekki remotely heldur gegnum skjá, lyklaborð og mús
* Setti síðan raspberry pi-ið upp í Tölvuni og setti deafult stillingar upp Country, Language, Timezone osfrv.
* Tengdi rspi við netið í skólanum
### Tími 2
Gat því miður ekki mætt í þennan tíma en
* las yfir `https://github.com/GunnarThorunnarson/VESM2CU/wiki/A%C3%B0-tengjast-Raspberry-Pi` og kynnti mér hvernig ég skrifa Halló heimur í strenginn.
* í greinini sem ég las fyrir ofan las ég líka um hvernig maður tengir raspberrypi við tölvuna gegnum VNC og horfði einnig á youtube video um VNC connection sérstaklega og tel mig vera hæfan í að gera það núna.

# Verkefni 2 VESM (15%)
### Blikkandi ljós og GPIO (3%)
* í byrjun tengdum við raspberry pi-ið gegnum SSH og skrifuðum inn kóðan sem var gefið okkur með verkefninu. Breyttum board í BSM og skiftum pinna 8 fyrir pinna 2.
* Tengdum síðan inn brauðbrettið og rasberry pi-ið einsog gert var á myndini með 100ohm resistor til að láta ljós blikka.
* linkur af videoi "https://www.youtube.com/watch?v=tN-ssZEhsN4"

### PIR hreyfiskynjarinn (4%)
* Við gerðum svipað verkefni og í tíma 1 nema við létum hreyfiskynjara stjórna ljósinu.
*Vídeo linkur af verkefninu. "https://youtu.be/qMeQubO7Meg"

### Pi NoIR V2 Camera (2%)
### Pi NoIR V2 Camera (2%)
### PIR og Pi Camera (4%)

# Verkefni 3 VESM (20%)
## 3.1. Arduino og Raspberry Pi (1%) 
### Munirinn á raspberry pi og arudiono
* Arduino og raspberry pi eru 2 vinsælustu tækin notuð af stúdentum á brautum eins og tölvubraut. 

* Arduino er örstýringa móðurborð. Örstýring er einföld tölva sem getur keyrt eitt forrit í einu, aftur og aftur. það er mjög auðvelt í notkun. Þau eru sjálfstæð flís. þær geta almennt verið notaðar með mjög litlum stuðningsumhverfi. Skynjara og annan vélbúnað er hægt að stjórna beint í gegnum inntak eða úttak. Þeir keyra ekki stýrikerfi. Frekar stíga þeir í gegnum kóðann sem þeim er gefinn.

* Raspberry pi er almenn tölva, venjulega með Linux stýrikerfi, og getu til að keyra mörg forrit. það er flóknara að nota en Arduino. Rasberrypi hefur margar mismunandi flísar, þar á meðal örgjörva til að búa til hagnýta tölvu. Til að stjórna inn- eða úttakstöngunum fyrir skynjara, mótora osfrv. verður þú að skrifa kóða á það sem stýrir neðri stigs hugbúnaðinum.

### Hvenær og afhverju getur það verið gagnlegt að tengja Arduino og Raspberry Pi saman?
* T.d ef að ég væri með róbot sem eldar mat með fastan kóða inní sér og er að streyma í beinni á netið mun ég nota raspberry myndavélina á róbottin sem eldar mat og streyma vídeoinu á netið. Þá vinna arduino og raspberry pi saman til að búa til matreiðsluþátt. 

## 3.2 Serial tenging, Arduino til RPi (2%)
### Láttu Arduino senda strenginn “Hello from Arduino” til Raspberry Pi. Raspberry Pi við móttöku prentar út strenginn og lætur LED blikka.

Ég fylgdi tutorialinu sem var gefið með verkefninu " How to Connect and Interface a Raspberry Pi With an Arduino"
* Skrifaði og keyrði Arduino kóðann í Arduino IDE og breytti honum aðeins í Raspberry Pi.Ég lét raspberry pi prenta út strenginn "hello arduino" og lætur led ljósin á arduinoinu blikka.
* Video linkur af verkefninu settu upp og í notkun "https://youtu.be/j_3m787YE2M"

## 3.3 Serial tenging, RPi til Arduino (2%)
* Ég fylgdi og las yfir upplýsinganar sem ég fann í ": Connect Your Raspberry Pi and Arduino Uno!"
* Ég skrifaði Arduino kóðann niður Arduino IDE í raspberry pi eins og beðið var um.
* passaði að nota "str.encode()"  til að breyta Unicode streng í bytes.
* Video linkur ""

## 3.4 Bluetooth tenging, RPi til snjallsíma (2%)

## 3.5 Bluetooth tenging, RPi til snjallsíma og LED (2%)

## 3.6 Bluetooth tenging, RPi til snjallsíma og Myndavél (2%)

## 3.7 Bluetooth og Serial tenging (3%)

## 3.8 SPI (1%)

## 3.9 Þráðlaus samskipti tveggja Arduino Uno með notkun nRF24L01. (2%)
