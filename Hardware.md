
## A projekthez felhasznált hardware elemek
 - Raspberry PI 4 4GB
 - Raspberry Pi HDMI IN Module, HDMI to CSI-2
 - T alakú GPIO próbapanel csatlakozó
 - Teljes méretű próbapanel 830 csatlakozással
 - 4 db Nyomógomb 12 V/DC 50 mA
 - WS2812B Led szalag 60 led/m
 - Alfanumerikus LCD modul 16 x 2
 - *Kisfeszültségű tápdugó, 5,5 x 2,1 mm
 - *A373 DC tápcsatlakozó 2.1mm-es aljzat próbapanelhez
 - *Mean Well LPV-100-5 LED transzformátor Állandó feszültségű 60 W 0 - 12 A 5 V/DC
 - *IEC-C14 lengő apa csatlakozó
 - *IEC-C13 hálózati anya kábel
 - *5,5mm x 2,1mmDC csatlakozó adapter apa
 - *5,5mm x 2,1mmDC csatlakozó adapter anya

<sup>\*Nem képezik a projekt jelentős részét, helyettesíthető vagy akár ki is lehet hagyni. A projektben csak kényelmességből vagy elérhetőség miatt került felhasználásra.</sup>

## Hardware elemek összerakása
![enter image description here](https://github.com/MaksymOnGit/ambiPi/blob/main/doc/scheme.png?raw=true)
A kényelmesség és esztétikai kinézet érdekében a Raspberry Pi egy T alakú GPIO csatlakozóval kapcsolódik a próbapanelre. A CSI-2 to HDMI átalakítón kívül minden más a próbapanelen keresztül kapcsolódik a Pi-ra. A tápot is innen kapja az 5V GPIO pin-en keresztül. Fontos megjegyezni, hogy ilyenkor a Pi-on lévő usb portot TILOS táplálás céljából használni.
A próbapanelen keresztül alapvetően 3 eszköz csatlakozik a pi-ra:
 - 16x2 LCD kijelző 4 Adatvonallal és 2 vezérlővonallal. A
   háttérvilágításhoz és működéshez az 5v-ot a próbapanelről kapja. A
   bekötés a [dokumentáció](https://asset.conrad.com/media10/add/160267/c1/-/en/000183045DS01/adatlap-183045-alfanumerikus-lcd-modul-16-x-2-szam-magassag-555-mm-kekfeher-gleichmann-ge-c1602b-tmi-jtr.pdf) alapján történt.
 - 4 db, 4 lábas vezérlő gomb, fel, le, jobbra, balra. Mindegyik egy-egy GPIO
   csatlakozót foglal. A 4 lábas gombok több helyet foglalnak viszont cserébe sokkal stabilabbak mint a kétlábas kapcsolók.
 - Címezhető LED szalag 1 db GPIO csatlakozót foglal el és szintén a
   próbapanelről kapja a táplálást. Figyelni kell arra, hogy ha 2
   méternél hosszabb szalagot szeretnénk üzemeltetni a táplálást külön
   vezetékeken adni. 3 méternél maximális terhelésnél a projektnél
   használt jumper vezetékek már érezhetően melegednek.
 
Az eszközök GPIO csatlakozókra kötésénél az esztétikai kinézeten és kényelmességen kívül más nem volt figyelembevéve.
   
 A meghajtáshoz egy 60 W 0-12A 5 V AC/DC táp lett felhasználva. Az adott projekthez "kicsit" túlzás, meg a felhasznált vezetékekkel és csatlakozókkal nem is lehetne teljesen kihasználni, de projekt készítés során csak ez volt elérhető.

Ezen kívül a tervrajznak nem része egy HDMI to CSI-2 átalakító, ami egy szalagkábelen keresztül kapcsolódik a Pi, kamera bemenetére. Ez lehetőséget ad HDMI-n bejövő videó stream-et kamera stream-ként történő feldolgozását.  