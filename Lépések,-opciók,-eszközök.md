# Forráskód vagy bytekód manipuláció?
## Forráskód
Elsőre a forráskód manipuláció egyszerűbbnek és látványosabbnak tűnhet. Itt közvetlenül meg lehet figyelni a mutációs eszköz működését, és a bonyolultabb nyelvi elemek mutációjára is lehetőség van. Viszont itt szükség van java szintaxis értelmező modulra, hogy a módosított forrráskódot előállíthassuk, illetve a fordítás jelentősen időigényesebb lehet.
## Bytekód
A már lefordított program bytekódját egyszerű módosítani (akár framework segítségével: ASM). Előállhatnak így "junk" mutációk, amik nem vezethetők vissza forráskódban elkövethető hibákra. Előnye, hogy a mutáció egyszerűen elvégezhető a memóriában is, és (egyébként is) kevésbé erőforrásigényes. Hátránya, ha a forrásban látni szeretnénk a mutációkat, azokat vissza kell követni.
## Compiler-integrated
Ha a mutációs eszköz a fordítóba van építve, az ötvözni tudja az előző két módszer jó tulajdonságait. Hátránya, hogy viszonylag bonyolult elkészíteni, és meglehetősen rugalmatlan (nem követi a Java verziószámokat, körülményes futtatni)
## Döntés
Valószínűleg a bytekód manipulációt fogom választani, mert alapvetően megfelel az igényeimnek, és elég egyszerű ahhoz, hogy az önálló labor alatt megvalósítható legyen.
# Mutációk beillesztése kódba
Erre csupán azt az egy példát találtam a meglévő eszközöknél, hogy a mutációkat elágazás-struktúrába teszi, és az aktuális mutáció flagek segítségével állítható be. Így nem kell az összes mutánst külön legenerálni, ami minden szempontból költségesebb művelet volna, és futtatás közben akkora előnyt nem jelent az elágazások hiánya.