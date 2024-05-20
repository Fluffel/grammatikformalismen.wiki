# Crash Course Feature Strukturen

## Features Deklarieren
Prinzipiell ist das Deklarieren von Featurestrukturen recht unkompliziert. Features werden lediglich in einem `feature{}` Umfeld deklariert. Die Dokumentationen hierzu ist recht gut elaboriert. Wir gehen also einfach von einem simplen Beispiel aus, das wir im Folgenden weiter benutzen werden (das Beispiel ist konstruiert und geht um Steine):
```
feature{
    FARBE<1, 2>: blau rot;
    FORM<1, 2>: rund eckig;
    GEWICHT<1, 3>: schwer leicht;
}
```
## Features Benutzen

Features werden bei der Definition von 'words' zugewiesen. Formal sind 'words' eigentlich Symbole unserer Grammatik*. Ich werde also Symbol und 'word' synonym füreinander verwenden und meine damit sozusage die Strings der words. Bei der Deklarierung von Symbolen, werden diesen Familien zugewiesen. Familien beschreiben unsere Verhältnisse von Kategorien, bzw. sie beschreiben die Kategorie der Symbole. Ich werde also auch von Kategorien von Symbolen sprechen. In unserem Beispiel wollen wir folgende words haben:
```
word a:stein: blau rund leicht;
word b:stein: rot rund leicht;
word c:stein: blau rund schwer;
word d:stein: blau eckig schwer;
```
und weitere zwei words:
```
word Kiste1:leichte_steine: leicht;
word Kiste2:schwere_steine: schwer;
```
Unsere Sprache soll Wörter (im formalen Sinn) der Art "Kiste{x} a a b" akzeptieren. Dem Symbol 'Kiste{x}' folgen Symbole $\in$ {a, b}, sozusagen die Steine (ein sehr konstruiertes Beispiel). Wir sehen, dass hier die Features lediglich hinter die Symbole geschrieben werden.\
Nun wollen wir die Kategorien erstellen, um unsere Sprache zu definieren. Wir sehen von der Deklarierung der words schon, dass wir die Kategorien `stein`, `leichte_steine` und `schwere_steine` haben wollen. Erst hier werden Features und Feature-IDs richtig angewandt. Es stellt sich heraus, dass Features, bzw. deren IDs in den Klammern '<>', hierbei verschiedene Funktionen erfüllen. Wir werden uns diese Funktionen genauer ansehen:
1. Einem Symbol $s$, wird immer eine Familie $f$ zugewiesen. Wenn wir nun in der Deklarierung den einzelnen Teilkategorien in $f$ IDs zuweisen, werden alle Features von $s$ an dieser Stelle "eingesetzt". Oder eher, es übertragen sich die Features von $s$ auf alle Kategorien dieser Deklarierung, nur werden keine Features übernommen, wenn keine Feature-ID gegeben ist (was am Ende, wie wir sehen werden, äquivalent dazu ist, eine ID zu verwenden, die oben in der Feature-Deklarierung nicht verwendet wird).\
Das ist etwas überraschend. Nehmen wir folgende Deklarierung an:\
    `family leichte_steine{
    entry: w<1> / s<1> / s<3> / s<2>;
    }`\
Wir haben oben `Kiste1` definiert, das zu `leichte_steine` gehört. Kiste hat das Feature `leicht`, dass nun auf alle `s` und auch `w` übertragen wird, also mit allen Features seiner Teilkategorien abgeglichen wird. Alle folgenden `s` dürfen also nicht `schwer` sein (bis auf das mit Feature-ID 2, aber dazu kommen wir noch). Es gibt also keine spezielle Syntax, um das Feature von `Kiste1` mit den anderen Symbolen abzugleichen. Das wird automatisch und überall gemacht, eben überall da, wo wir Features mit Feature-IDs setzen.

2. Feature-IDs haben an sich zwei Funktionen:
- Zum Einen sind sie dazu da, zu bestimmen, welche Features überhaupt betrachtet werden sollen. Hier kommt die Feature-Deklarierung ins Spiel. In unserem Beispiel nimmt Feature 2 nur FORM und FARBE in Betracht. Aus diesem Grund darf das erste Symbol rechts von `Kiste1` `schwer` sein. Wir formulieren das noch einmal konkreter:\
`Kiste1` gleicht seine Features mit denen seiner Teilkategorien ab. Feature-ID <2> sagt dabei, dass wir uns von `Kiste1` nur FORM und FARBE ansehen, also nicht GEWICHT. `Kiste1` hat keine Features von FORM und FARBE. Somit werden hier im Prinzip keine Features zum Abgleichen herangenommen und hier könnte jegliches Symbol der Kategorie `stein` stehen.\
Wichtig ist also, die ID bezieht sich nur darauf, welche Features von `Kiste1` betrachtet werden. Wir haben damit Kontrolle, unter welchen Features der Kategorie oder der Familie Kongruenz mit den einzelnen Teilkategorien geschaffen werden soll. Was die ID nicht bestimmt, ist welche Features von den Teilkategorien übernommen werden!
- Während die IDs limitierende Parameter für Features der Kategorie selbst setzen (wie gerade beschrieben), bestimmen sie auch Kongruenz *unterhalb* der Symbole. Das ist fundamental eine andere Funktionalität, die in OpenCCG einfach so implementiert ist. Nehmen wir ein etwas anderes Beispiel an:\
`family schwere_steine2{
    entry: w<1> / s<1> / s<3> / s<1>; # <- das hier ist das "erste" s.
    }`\
Hier müssen das erste `s`, sowie das letzte `s` Kongruenz in den Features zeigen. Das Wort "Kiste2 c c d" würde also nicht akzeptiert werden, da das letzte `s` ('c') `rund` ist und das erste `s` ('d') `eckig`. Dass hier die Features der beiden Kategorien kongruent sein müssen, liegt also daran, dass beide dieselbe Feature-ID haben (1). Es könnte hier jedoch auch <2> oder <3> benutzt werden, um die Kongruenz zu schaffen. Der Unterschied läge dann nur darin, welche Features von 'Kiste2' verwendet werden (welche ID könnte verwendet werden, damit "Kiste2 a b a" akzeptiert werden würde, "Kiste2 a a b" jedoch nicht?).
3. Bei der Betrachtung von Features von Teilkonstituenten, werden alle Features dieser Teilkonstituenten verwendet. Genauer, es werden alle Features genommen, die von diesem Symbol übertragen werden. Sehen wir uns ein Beispiel an einer neuen Kategorie `stein` an:\
`family stein{
    entry: s<1>;
}`\
Die Feature ID 1 bedeutet in unserem Fall, dass all Features dieser Kategorie (`stein`) betrachtet werden. Lesen wir nun 'Kiste2 d' ein, bekommen wir folgende resultierende Kategorie:\
`w<1>{blau, eckig, schwer} / s<1>{blau, eckig, schwer}/ s<3>{schwer}`\
`stein` gibt also alle Features weiter, bzw. alle Features von <1>, da wir die Kategorie `stein` so definiert haben. Dadurch, dass in `Kiste2` nun Kongruenz zwischen dem ersten `s` , dem letzten `s` und `w` besteht, haben nun alle drei dieser Kategorien dieselben Features (unabhängig von der Restriktion durch Features, wie in 2.1 beschrieben). `s<3>` hingegen, benutzt nur das Feature von `Kiste2`. ID 3 ist GEWICHT zugewiesen und somit haben wir hier `schwer`. Anders ausgedrückt, die Features von 'd' werden einzig von der Feature-ID seiner Kategorie (`stein`) beeinflusst, nicht jedoch von der ID in `schwere_steine`.

*Was in OpenCCG 'words' sind, sind formal Symbole, die in Konkatenation Wörter ergeben. Eine Menge an Wörtern ist dann unsere Sprache.
## Ausprobieren
Hier ist es sehr hilfreich die einzelnen Beispiele einmal selbst in die Hand zu nehmen und auszuprobieren. Um Einsicht in die Vorgänge zu bekommen, bietet es sich an die Eingaben mit folgenden Einstellungen auszuführen:
`:vison (FN)` (erstellt Baumgrafiken nach Eingabe), `:derivs` (zeigt alle Ableitungen), `:feat` (zeigt Features mit an).\
Die gelisteten Parameter müssen dazu in der Art wie sie hier aufgeführt einfach einmal bei der Ausführung von tccg eingegeben werden. Weitere Einstellungen lassen sich mit `:h` anzeigen.

