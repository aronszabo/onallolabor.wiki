## Cikk
A PIT induláskor egy fő vezérlő process jön létre, és ez hozza létre a gyerek processeket minden egyes mutánshoz. Erre biztonsági okokból van szükség, így a tesztelt program nem töltődik be a fő processbe (és ha valami hiba történik, nem száll el a program). Mutánsok generálásakor a bytecodeban történnek változások a mutációs operátorok alapján. A PIT kiszűri azokat a változtatásokat, amik értelmetlenek (junk).  
Első lépésben a mutáns még nem jön létre, csak az azonosító paraméterei. A mutánst a gyerek process hozza létre a memóriában, tehát nem íródik lemezre.
