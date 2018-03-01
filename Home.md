# 1-2. hét
Az önálló laborom témájának a mutációs tesztelést választottam. Célom a félévben elmélyülni ebben a témában, és egy saját mutációs tesztelő eszközt létrehozni. Az első héten két mutációs tesztelő eszközt próbáltam ki:
* [PIT](http://pitest.org/)
* [Major](http://mutation-testing.org/)

Ezek az eszközök Java nyelvű projektek mutációs variánsait állítja elő, illetve értékelik a meglévő JUnit teszteket sorlefedettség és mutációs pontszám alapján. A PIT-et Maven, a Major-t Ant segítségével futtattam. Kipróbáltam a kiadott példákat, majd lefuttattam őket a Projekt Labor tantárgyra készített vasútmodell programra, amik ugyancsak tartalmaztak Unit teszteket. A PIT 9%-os mutációs pontszámot adott a teljes projektre, ennek magyarázata lehet, hogy nem írtunk teszteket a UI részhez, csak a modellhez. A modell osztályoknál nagyobb ez a pontszám.  
A mutációs operátorok változtatására az egyes csomagok eredményei eltérően változtak, volt, ahol az új operátorok jobban passzoltak a kódhoz, volt, ahol kevésbé. Próbálkoztam a mutációs érték javításával is a tesztkészlet kibővítésével.
Úgy tűnik, a Major fordítója régebbi Java verziót használ, nem ismeri a Lambda kifejezéseket. Mivel ezeket használtuk a kódban, a programunk nem fordult le a Major-ral.
## 3-4.hét
Folyamatábra a mutációs testelésről (pit, major, saját)  
Lépések, opciók, lehetséges eszközök (bytecode manipuáció egyszerű program)  
shell script a tesztfuttatásra (mvn)  
egyszerű eszköz tervezése  
(virtuális gépes major)