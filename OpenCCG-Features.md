# Crash Course Feature Strukturen

## Features Deklarieren
Die Dokumentationen sind hierfuer eigentlich ausreichen verstaendlich. Es ist etwas verwirrend, was es genau bedeutet, den Features 'Feature-IDs' zuzuweisen. Da die Verwirrung dadurch jedoch erst spaeter aufkommt, werden wir einfach mal davon ausgehen, dass das Zuweisen von IDs sinnvoll ist. Wir benutzen fuer unsere Beispiele also angenommen mal folgende Feature-Struktur (fuer Steine):
```
feature{
    FARBE<1, 2>: blau rot;
    FORM<1, 2>: rund eckig;
    GEWICHT<1, 3>: schwer leicht;
}
```
## Features Benutzen

Features werden bei der Definition von Woerten zugewiesen und bei den Definitionen von Kategorien angewandt. Das Zuweisen ist auch noch recht gut verstaendlich und erfolgt beim Deklarieren von Woerten. In unserem Beispiel wollen wir verschiedene Steine haben:
```
word a:stein: blau rund leicht;
word b:stein: rot eckig leicht;
```
und eine Kiste:
```
word Kiste:leichte_steine: leicht;
```
In diesem Beispiel wollen wir Woerter (Konkatenationen von Symbolen)* akzeptieren der Art "Kiste a a b", also dem Symbol 'Kiste' folgen Symbole $\in$ {a, b}, sozusagen die Steine (ein sehr konstruiertes Beispiel). Wir sehen, Features werden lediglich hinter die Symbole geschrieben.\
Nun wollen wir Kategorien erstellen, um unsere Sprache zu definieren. Es stellt sich heraus, dass Features, bzw. deren IDs in den Klammern '<>', hierbei verschiedene Funktionen erfuellen. Wir werden uns diese hier genauer ansehen:\
1. Einem Symbol s, wird immer eine family f zugewiesen. Wenn wir nun in der Deklaration der Kategorie f die '<>' Klammern verwenden, werden alle Features von s an dieser Stelle "eingesetzt".\
Das ist etwas ueberraschend. Nehmen wir folgenden Deklaration an:\
    `family schwere_steine1{
    entry: w<1> / s<1> / s<3> / s<2>;
    }`\
Wir haben oben `Kiste` definiert, das zu `schwere_steine` gehoert. Kiste hat das Feature `leicht`, dass nun auf alle s und auch w uebertragen wird. Alle folgenden s duerfen also nicht `schwer` sein (bis auf das mit Feature 2, aber dazu kommen wir noch). Es gibt also keine spezielle Syntax, um das Feature von `Kiste` mit den anderen Symbolen zu vergleichen. Das wird automatisch und ueberall gemacht, eben ueberall da, wo wir eckige Klammern setzen.

2. Feature-IDs haben an sich zwei Funktionen:
- Zum Einen sind sie dazu da zu bestimmen, welche Features ueberhaupt betrachtet werden sollen. Hier kommt die Feature-Deklaration ins Spiel. In unserem Beispiel nimmt Feature 2 nur GEWICHT in betracht. Aus diesem Grund darf in unserem Beispiel aus 1. deswegen das erste Symbol rechts von 'Kiste' `schwer` sein. Wichtig ist, die ID bezieht sich hierbei nur darauf welche Features von 'Kiste' betrachtet werden. Wir haben damit Kontrolle, mit welchen Features der Kategorie die einzelnen Symbole verglichen werden sollen. In unserem Beispiel soll also das erste s nur mit FORM und FARBE von `Kiste` verglichen werden. Was die ID nicht bestimmt, ist welche Features von 's' genommen werden!
- Waehrend die IDs limitierende Parameter fuer Features der Kategorie selbst setzen (wie gerade beschrieben), bestimmen sie auch Konkruenz *unterhalb* der Symbole. Nehmen ein etwas anderes Beispiel an:\
`family schwere_steine2{
    entry: w<1> / s<1> / s<3> / s<1>;
    }`
, bedeutet das, dass das erste `s` rechts neben 'Kiste', als auch das letzte `s` kongruent in den Features sein muessen. Das Wort "Kiste a a b" wuerde also nicht akzeptiert werden, da linkeste `s` ('a') `blau` ist und das rechteste `s` ('b') `rot` ist. Beide habe jedoch Feature ID 1 und muessen deshalb kongruent in den Features sein.
3. Wir haben gesehen, wie Features-IDs zum einer Kategorie genauer eingrenzen und wie sie Kongruenz innerhalb der Symbole schaffen. Bei der Frage von Kongruenz werden hierbei alle Features angesehen, die von diesem Symbol uebertragen oder mitgenommen werden. Hier ein Beispiel:
`family stein{
    entry: s<1>;
}`
Wir definieren nun die Kategorie `Stein`. Die Feature ID 1 bedeutet in unserem Fall, dass all Features von Symbolen uebernommen werden. Lesen wir nun 'Kiste a' ein und nehmen an, dass `Kiste` zu `schwere_steine2` gehoert, dann bekommen wir folgende resultierende Kategorie:\
`w<1>{blau, rund, leicht} / s<1>{blau, rund, leicht}/ s<2>`\
`Stein` gibt also alle Features weiter. Dadurch, dass in `Kiste` nun kongruenz zwischen dem ersten `s` , dem Letzten und `w` besteht, haben nun alle drei dieser Kategorien die selben Features (unabhaengig von der Restriktion durch Features, wie in 2.1 beschrieben).

*Nicht zu verwirren mit der Syntax von OpenCCG: Was in OpenCCG 'words' sind, sind formal Symbole, die in Konkatenation Woerte ergeben. Eine Menge an Woertern ist dann unsere Sprache.
## Ausprobieren
Hier ist es sehr hilfreich die einzelnen Beispiele einmal selbst in die Hand zu nehmen und auszuprobieren. Um Einsicht in die Vorgaenge zu bekommen, bietet es sich an die Eingaben mit folgenden Einstellungen auszufuehren:
`:vison (FN)` (erstellt Baumgrafiken nach eingabe), `:derivs` (zeigt alle Ableitungen), `:feat` (zeigt Features mit an).\
Die gelisteten Parameter muessen dazu in der Art wie sie hier aufgefuehrt sind vor einer Eingabe einfach einmal eingegeben werden. Mehr Einstellungen lassen sich mit `:h` anzeigen.

