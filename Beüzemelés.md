## LED szalag felszerelés
A LED szalagot a TV/Monitor hátuljára kell rögzíteni. Ehhez mindenképpen ajánlott a TV/Monitor-t kijelzővel lefele egy puha felületre helyezni és így végezni a rögzítést. A LED szalag felragasztása előtt töröljük át a felületet egy nedves törlőkendővel majd egy száraz kendővel töröljük szárazra. A rögzítést bármelyik saroknál kezdhetjük a lényeg, hogy a LED szalag eszközre csatlakoztatott végétől kezdődően óra mutató járásával megegyezően ragasszuk fel és figyeljünk arra, hogy az egymással szemközti oldalak LED száma megegyezzen.
![enter image description here](https://github.com/MaksymOnGit/ambiPi/blob/main/doc/Bottom.png?raw=true)
![enter image description here](https://github.com/MaksymOnGit/ambiPi/blob/main/doc/Left.png?raw=true)
![enter image description here](https://github.com/MaksymOnGit/ambiPi/blob/main/doc/Top.png?raw=true)
![enter image description here](https://github.com/MaksymOnGit/ambiPi/blob/main/doc/Right.png?raw=true)
Miután felragasztottuk a LED szalagot a maradékot a megjelölt helyen vágjuk le.
![enter image description here](https://github.com/MaksymOnGit/ambiPi/blob/main/doc/Cut.png?raw=true)
[Kép forrás](https://youtu.be/qPEbh9OCCcc)
## Csatlakoztatás
### PC
A számítógép videókimenetét csatlakoztassuk az eszköz HDMI bemenetére és azt a kijelzőt amire a szalagot felragasztottuk, az operációs rendszerben tükrözzük a csatlakoztatott kimenetre. A tükrözés beállítása különböző operációs rendszereken eltérhet. Az alábbi képek Windows 10 operációs rendszeren való beállítás mutatják.
![enter image description here](https://github.com/MaksymOnGit/ambiPi/blob/main/doc/BeforeCopy.png?raw=true)
![enter image description here](https://github.com/MaksymOnGit/ambiPi/blob/main/doc/AfterCopy.png?raw=true)
### TV
Abban az esetben ha a TV-nek van pass trough HDMI outputja akkor az eszközt érdemes arra kötni. Ha a TV nem rendelkezik ilyen outputtal akkor szükség van egy HDMI splitter eszközre aminek az egyik kimenetére kell kapcsolni a készüléket a másikra meg a TV-t.
## Beállítások
### Működéshez szükséges
Kapcsolja be a készüléket azzal, hogy ráköti a tápot. Egy kis idő elteltével a készülék bekapcsol és a led kijelzőn a Brightness beállítás jelenik meg. A fel vagy le gombokkal navigáljon el a "LED res. width" menü pontig. A jobbra és balra gombok segítségével adja meg, a LED-ek számát széllességben és vonjon ki belőle egyet. Majd a "LED res. height" menü pontra váltva ugyan ezt hajtsa végre csak a magasságra.
Ha az oldalak nem a megfelelő helyre kerültek akkor navigáljon el a "Top/Right/Bottom/Left Start" menü pontokig és a jobbra balra gombok segítségével adja meg minden oldal kezdeti led sorszámát a saroktól kezdve.
### Kiegészítő
"Red/Green/Blue strength" Ebben menü pontban az egyes színek erősségét lehet állítani abban az esetben ha valamelyik színt túlságosan dominánsnak látja.
"Gamma correction" Alapértelmezetten be van kapcsolva és ajánlott is napi használathoz. Viszont videó felvétel esetén ajánlott kikapcsolni, ezzel pontosabb színeket érve el a videó felvételen.
"Framerate" Ez egy informatív menü pont. Itt láthatja az eszköz aktuális teljesítményét. A szám csökkenő értéke valamilyen hiba jelenségre utal. Például az eszköz túlmelegedésére ha egy zárt nem szellőző helyen van az eszköz.
"Web server" Itt be lehet kapcsolni a teljesítmény monitorozó módot. Az eszköz "ambiPi" nevű vezetéknélküli hálózati pontot hoz létre amire kapcsolódva élőben megfigyelhető az eszköz hőmérséklete és teljesítmény mutatója.
"Brightness" Ebben a menü pontban állítható a háttérvilágítás fényereje 0 és 255 érték között.

Ezzel a beüzemeltetés végéhez értünk. Kellemes szórakozást.