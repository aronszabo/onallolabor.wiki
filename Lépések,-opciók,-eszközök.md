# Forráskód vagy bytekód manipuláció?
## Forráskód
Elsőre a forráskód manipuláció egyszerűbbnek és látványosabbnak tűnhet. Itt közvetlenül meg lehet figyelni a mutációs eszköz működését, és a bonyolultabb nyelvi elemek mutációjára is lehetőség van. Viszont itt szükség van java szintaxis értelmező modulra, hogy a módosított forrráskódot előállíthassuk, illetve a fordítás jelentősen időigényesebb lehet.
## Bytekód
A már lefordított program bytekódját egyszerű módosítani (akár framework segítségével: ASM). Előállhatnak így "junk" mutációk, amik nem vezethetők vissza forráskódban elkövethető hibákra. Előnye, hogy a mutáció egyszerűen elvégezhető a memóriában is, és (egyébként is) kevésbé erőforrásigényes. Hátránya, ha a forrásban látni szeretnénk a mutációkat, azokat vissza kell követni.
## Compiler-integrated
Ha a mutációs eszköz a fordítóba van építve, az ötvözni tudja az előző két módszer jó tulajdonságait. Hátránya, hogy viszonylag bonyolult elkészíteni, és meglehetősen rugalmatlan (nem követi a Java verziószámokat, körülményes futtatni), és ilyenkor a mutánsokat fileba kell írni.
## Döntés
Valószínűleg a bytekód manipulációt fogom választani, mert alapvetően megfelel az igényeimnek, és elég egyszerű ahhoz, hogy az önálló labor alatt megvalósítható legyen.
# Coverage
Ahhoz, hogy tudjuk, a mutációkat hova kell beilleszteni a kódba, tudni kell, hogy a vizsgált tesztre mely részek fognak lefutni a programból. 
## Static analysis
Megvizsgáljuk, hogy a teszt milyen függvényeket hív meg az eredeti programból. Ehhez egy forráskód értelmezőre van szükség, de a bytecode framework is jó lehet. Ki kell szűrni azokat a programrészeket (libraryket), amik nem tartoznak szorosan a vizsgált programhoz. Hibája, hogy a static{} kódokat figyelmen kívül hagyja, mivel azokat nem hívja semmi (PIT).
## Naming conventions
A módszer lényege az, hogy a teszt/tesztkészlet nevéből konvenciók alapján következtetünk, melyik részek/osztályok fognak futni a programból. Ez a módszer igen pontatlan lehet, ha nem követjük pontosan a szabályokat (és egyébként is). Előnye viszont, hogy nagyon egyszerű megvalósítani.
## Döntés
Valószínűleg, mivel úgy látom az ASM képes modellt alkotni a vizsgált bytekódról, statikus analízisre is alkalmas lehet, sőt egyúttal a mutációkat is el lehet végezni.
# Mutációs operátorok
Úgy látom, egy meglévő operátor készletet könnyen ki lehet egészíteni továbbiakkal, úgyhogy ezt a részt a projekt legvégén finomhangolnám. Kezdésnek elég lehet egy néhány operátorból álló készlet.
# Mutációk beillesztése kódba
Erre csupán azt az egy példát találtam a meglévő eszközöknél, hogy a mutációkat elágazás-struktúrába teszi, és az aktuális mutáció flagek segítségével állítható be. Így nem kell az összes mutánst külön legenerálni, ami minden szempontból költségesebb művelet volna, és futtatás közben akkora előnyt nem jelent az elágazások hiánya.
# "Junk" mutációk kiszűrése
Erre a lépésre szükség lehet, ha széles operátorkészlettel dolgozunk és véges erőforrással.
# Tesztek futtatás, kiértékelés (keretprogram)
Ez a rész valószínűleg shell scripttel oldható meg hatékonyan, esetleg saját programot használnék a shell scripten belül. Az Early Exit megoldhatónak tűnik, viszont a loop detection-t fogalmam sincs, hogyan csináljam...
# Kimenet formátuma
Egy egyszerű (akár C++) programmal megoldható a kimenet igényes HTML formátumba alakítása. Ebben szerepelne az egyes tesztek kódlefedettsége (ha tud ilyet majd a program), és mutációs pontszáma. Ha nem túl bonyolult megoldani, akkor további információk az egyes (túlélő/megölt) mutációkról: mutációs operátor, függvénynév, utasítás a bytecodeban...