## Cikk
A PIT induláskor egy fő vezérlő process jön létre, és ez hozza létre a gyerek processeket minden egyes mutánshoz. Erre biztonsági okokból van szükség, így a tesztelt program nem töltődik be a fő processbe (és ha végtelen loopba kerül, akkor a fő process kilőheti). Mutánsok generálásakor a bytecodeban történnek változások a mutációs operátorok alapján. A PIT kiszűri azokat a változtatásokat, amik értelmetlenek (junk).  
Első lépésben a mutáns még nem jön létre, csak az azonosító paraméterei. A mutánst a gyerek process hozza létre a memóriában, tehát nem íródik lemezre.  
Csak azok a tesztek futnak le egy mutánsra, amik lefedik az adott mutációt.
## Különbség a Pit és a Major közt
A két mutációs tesztelő eszköz közötti legnagyobb különbség az, hogy a Pit a memóriában hajtja végre a változásokat, míg a Major a mutációkat egy saját fordító segítségével belefordítja a bájtkódba (és ez a lemezre is íródik):

      public int eval(int x){  
        int a = 3, b = 1, y;  
        y = (M_NO==1)? a + x:  
            (M_NO==2)? a / x:  
            (M_NO==3)? a % x:  
        a * x; // original  
        y += b;  
        return y;  
      }

A Major továbbá egy régebbi Java verziót használ, ami sajnos nem ismeri a Lambda kifejezéseket.