
### Vorbemerkungen

Bitte beachten Sie die [allgemeinen Hinweise zu Grammatikentwicklungs-Aufgaben](https://github.com/coli-saar/grammatikformalismen/wiki/Grammatikentwicklungs%E2%80%90Aufgaben).

Wir verwenden für diese Übung den OpenCCG-Parser. Die Verwendung des Parsers wird auf Webseiten erklärt, die ich in dieses Wiki kopiert habe: [grundlegendes Tutorial](https://github.com/coli-saar/grammatikformalismen/wiki/VisCCG-Tutorial); [einige weiterführende Tips](https://github.com/coli-saar/grammatikformalismen/wiki/VisCCG-and-OpenCCG); [writing a grammar from scratch](https://github.com/coli-saar/grammatikformalismen/wiki/OpenCCG-Writing-a-grammar-from-scratch). Ignorieren Sie bitte alles, was die Tutorials zu den Themen VisCCG, Semantik und Expansions sagen; für diese Übung benötigen wir sie nicht. Der relevante Teil des grundlegenden Tutorials beginnt im Abschnitt ["The big payoff: testing the grammar"](https://github.com/coli-saar/grammatikformalismen/wiki/VisCCG-Tutorial#the-big-payoff--testing-the-grammar).

Featurestrukturen werden in den OpenCCG-Tutorials nicht gut erklärt und sind in OpenCCG etwas eigenartig implementiert. Die [beste Erklärung](https://docs.google.com/document/d/1lPuK_Urt_aySHi91HpwS1Ks2ULEHlN_XIgLj9qfkqlE/edit), die ich kenne, stammt von
früheren Tutor:innen dieser Vorlesung.





### Installation von OpenCCG


Installieren Sie den [OpenCCG-Parser](https://github.com/OpenCCG/openccg). 
Eine detaillierte Installationsanleitung finden Sie [am Ende dieser Wiki-Seite](#hinweise-zur-installation-von-openccg).

Parsen Sie
mit der mitgelieferten englischen Grammatik (im Verzeichnis
[$OPENCCG_HOME/ccg-format-grammars/tiny](https://github.com/OpenCCG/openccg/tree/master/ccg-format-grammars/tiny)) die Sätze "the teachers
buy a book" und "he rented her a DVD". 
Geben Sie als Lösung dieser
Aufgabe die möglichen Ableitungen (ohne Semantik und Features) an, die
der CCG-Parser findet. 

Warum ist es korrekt, dass die Grammatik
mehrere Ableitungen für "the teachers buy a book" zulässt?


### Grammatikfragment

Schreiben Sie eine OpenCCG-Grammatik für einfache deutsche Verbletzt- und
Relativsätze. Ihre Grammatik soll die folgenden Ausdrücke korrekt
analysieren (und fehlerhafte Varianten natürlich ablehnen):

(1) der Mann die Frau liebt  
(2) das Kind schläft  
(3) der Mann der die Frau liebt schläft  
(4) die Frau die der Mann liebt schläft

Geben Sie zusammen mit Ihrer Grammatik mindestens zehn grammatische
und fünf ungrammatische Sätze an, die Ihre Grammatik korrekt
verarbeitet. 

Gehen Sie dabei folgendermaßen vor:

1. Analysieren Sie zunächst Verbletztsätze ohne Relativsätze
  wie (1) und (2). Sie können sich auf kanonische Wortstellung (erst
  Subjekt, dann Objekt, dann Verb) sowie definite Singular-NPs
  einschränken, aber Ihre Grammatik muss intransitive und transitive
  Verben zulassen und Kasus und Genus korrekt verarbeiten. Bei der
  Wortstellung der NPs können Sie sich auf eine kanonische Variante
  beschränken.
2. Erweitern Sie dann Ihre Grammatik um Subjektrelativsätze wie
  (3). Überlegen Sie dazu, mit was für Kategorien sich ein
  Relativpronomen auf der rechten und linken Seite verbinden möchte.
  Sie können davon ausgehen, dass der Satz kein Komma
  enthält.
3. Erweitern Sie schließlich Ihre Grammatik um
  Objektrelativsätze wie (4), und zwar ohne zusätzliche Lexikoneinträge für
  Verben einzuführen. Die Regeln für Typeraising und crossed
  composition könnten hier hilfreich sein.

Achten Sie darauf, dass Sie in ihrer CCG-Grammatik die richtigen
kombinatorischen Regeln erlauben. Insbesondere sollten Sie dafür
sorgen, dass die Substitutions-Regel (>S) nicht verwendet
wird. (Sie hat außer dem Namen nichts mit Substitution in TAG zu tun.)


Beachten Sie für die zweite Teilaufgabe (Subjektrelativsätze): OpenCCG verlangt, dass verschiedene
`word`-Deklarationen verschiedene Wort-Grundformen
deklarieren. Sie müssen deshalb den `word`-Eintrag für das
Relativpronomen anders schreiben als für den gleichlautenden Artikel,
also z.B. `word der: SubRel { ... }` und
`word _der Det { ... }`. Die einzelnen Wortformen, die dann innerhalb des
`word`-Blockes definiert werden, dürfen die gleichen sein.


### Nicht kontextfreie Sprachen

In dieser Aufgabe schreiben Sie eine OpenCCG-Grammatik für eine
nicht-kontextfreie Sprache. Versuchen Sie dafür zunächst, eine
Grammatik für die Sprache $`\mathrm{COUNT}(3) = \{ a^n b^n c^n \mid n \geq 1\}`$ zu
schreiben. Das wird Ihnen nicht gelingen (ich erkläre in der Übung,
warum; Sie können ja schon mal drüber nachdenken).

Schreiben Sie daher stattdessen eine (übergenerierende) Grammatik $G$,
so dass (a) $\mathrm{COUNT}(3) \subseteq L(G)$ und (b) alle anderen Strings in
$L(G)$ ebenfalls gleich viele $a$'s, $b$'s und $c$'s enthalten. Sie werden crossed composition dafür brauchen. Geben
Sie einen String an, der in der Sprache $L(G)$ Ihrer Grammatik, aber
nicht in $\mathrm{COUNT}(3)$ ist.

Begründen Sie dann präzise, warum $L(G)$ keine kontextfreie Sprache
ist. Tipp: Denken Sie daran, dass kontextfreie Sprachen unter Schnitt mit
regulären Sprachen abgeschlossen sind; wenn also eine Sprache $L_2$
regulär ist und $L_1 \cap L_2$ nicht kontextfrei, dann kann auch
$L_1$ nicht kontextfrei sein.



### Hinweise zur Installation von OpenCCG

Ich finde die Erklärung auf der OpenCCG-Github-Seite zur Installation von OpenCCG nicht besonders lesbar. Daher die wichtigsten Punkte hier auf deutsch zusammengefasst.

Ich unterstelle, dass Sie unter Linux oder MacOS arbeiten. Für Windows
müssen Sie mit der Kommandozeile vertraut sein oder gleich [Cygwin](https://www.cygwin.com) oder [WSL](https://learn.microsoft.com/de-de/windows/wsl/install) installieren.

0. Auf Ihrem System müssen Java und **Python 2** installiert sein. Sie verwenden wahrscheinlich Python 3; damit wird das ccg2xml-Tool in OpenCCG nicht funktionieren. Sie können ein [Anaconda-Environment](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) für Python 2.7 mit dem Befehl `conda create -n py27 python=2.7` installieren. Wenn Sie einen Mac mit Apple Silicon (z.B. M1-Chip) verwenden, müssen Sie eine Rosetta-Shell öffnen und den Befehl `CONDA_SUBDIR=osx-64 conda create -n py27 python=2.7` verwenden, da Python 2.7 auf Apple Silicon nicht unterstützt wird.

1. Die aktuelle Version von OpenCCG aus dem [Sourceforge-Repository](http://sourceforge.net/projects/openccg/files/) herunterladen, auspacken und nach Bedarf irgendwohin verschieben.   

2. [PLY](https://www.dabeaz.com/ply/) herunterladen und auspacken ([hier](http://www.dabeaz.com/ply/ply-3.4.tar.gz) der direkte Download-Link).

3. `ply-3.4/ply/*.py` ins `bin`-Verzeichnis der OpenCCG-Distribution kopieren.

4. Environment-Variablen setzen:
   - OPENCCG_HOME auf das Verzeichnis der OpenCCG-Distribution (`.../openccg`)
   - JAVA_HOME auf das Verzeichnis Ihrer Java-Distribution setzen
   - ggf. `$OPENCCG_HOME/bin` zu PATH hinzufügen

5. Jetzt müssten Sie `ccg2xml.py` sowie `tccg` ausführen können; siehe das
   OpenCCG-Wiki unter 3
   für mehr Informationen.
   
Auf meinem Computer (einem Mac) tun es die folgenden Befehle (`$` ist die Eingabeaufforderung):

```
$ tar xvf ~/Downloads/openccg-0.9.5.tar
$ tar xzvf ~/Downloads/ply-3.4.tar.gz
$ cp ply-3.4/ply/*.py openccg/bin/
$ export OPENCCG_HOME=/Users/koller/Documents/workspace/OpenCCG/openccg/
$ export JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-15.jdk/Contents/Home
$ export PATH=$OPENCCG_HOME/bin:$PATH
```



