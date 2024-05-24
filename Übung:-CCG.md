
### Vorbemerkungen

Bitte beachten Sie die [allgemeinen Hinweise zu Grammatikentwicklungs-Aufgaben](https://github.com/coli-saar/grammatikformalismen/wiki/Grammatikentwicklungs%E2%80%90Aufgaben).

Wir verwenden für diese Übung den OpenCCG-Parser. Die Verwendung des Parsers wird auf Webseiten erklärt, die ich in dieses Wiki kopiert habe: [grundlegendes Tutorial](https://github.com/coli-saar/grammatikformalismen/wiki/VisCCG-Tutorial); [einige weiterführende Tips](https://github.com/coli-saar/grammatikformalismen/wiki/VisCCG-and-OpenCCG); [writing a grammar from scratch](https://github.com/coli-saar/grammatikformalismen/wiki/OpenCCG-Writing-a-grammar-from-scratch). Ignorieren Sie bitte alles, was die Tutorials zu den Themen VisCCG, Semantik und Expansions sagen; für diese Übung benötigen wir sie nicht. Der relevante Teil des grundlegenden Tutorials beginnt im Abschnitt ["The big payoff: testing the grammar"](https://github.com/coli-saar/grammatikformalismen/wiki/VisCCG-Tutorial#the-big-payoff--testing-the-grammar).

Featurestrukturen werden in den OpenCCG-Tutorials nicht gut erklärt und sind in OpenCCG etwas eigenartig implementiert. Ein genauerer Einblick in Feature Strukturen findet sich [hier](https://github.com/Fluffel/grammatikformalismen/wiki/OpenCCG-Features). Eine [weitere Erklärung](https://docs.google.com/document/d/1lPuK_Urt_aySHi91HpwS1Ks2ULEHlN_XIgLj9qfkqlE/edit) stammt von
früheren Tutor:innen dieser Vorlesung.

Weitere Tips zur Benutzung von OpenCCG findet ihr [am Ende dieser Seite](#weitere-tipps-zur-anwendung).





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

#### Programmiersprachen installieren

Auf Ihrem System müssen [Java](https://www.java.com/de/) und **Python 2** installiert sein. Sie verwenden wahrscheinlich Python 3; damit wird das ccg2xml-Tool in OpenCCG nicht funktionieren. 

Sie können ein [Anaconda-Environment](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) für Python 2.7 mit dem folgenden Befehl installieren:

```
conda create -n py27 python=2.7
```

Wenn Sie einen Mac mit Apple Silicon (z.B. M1-Chip) verwenden, müssen Sie eine [Rosetta-Shell](https://apple.stackexchange.com/questions/428768/on-apple-m1-with-rosetta-how-to-open-entire-terminal-iterm-in-x86-64-architec) öffnen und den folgenden Befehl verwenden, da Python 2.7 eigentlich veraltet ist und auf Apple Silicon nicht mehr unterstützt wird.

```
CONDA_SUBDIR=osx-64 conda create -n py27 python=2.7
```

Sie können dann Ihr Python-2-Environment wie folgt aktivieren (und testen, dass es richtig installiert ist):

```
$ conda activate py27

(py27) $ python --version
Python 2.7.18 :: Anaconda, Inc.
```

In Ihrem Python-2-Environment muss das Paket `ply` installiert sein:

```
(py27) $ pip install ply
```


#### OpenCCG herunterladen

Laden Sie die aktuelle Version von OpenCCG aus dem [Sourceforge-Repository](http://sourceforge.net/projects/openccg/files/) herunter, packen Sie sie aus und verschieben Sie das ausgepackte Verzeichnis nach Bedarf irgendwohin.

#### Environment-Variablen setzen
   - OPENCCG_HOME auf das Verzeichnis der OpenCCG-Distribution (`.../openccg`) setzen:\
        `export OPENCCG_HOME={Pfad zum openccg Ordner}`
   - JAVA_HOME auf das Verzeichnis Ihrer Java-Distribution setzen:\
        `export JAVA_HOME={Pfad zum /bin Ordner der Java-Installation}`\
Der Pfad zum /bin Ordner kann mit dem Befehl `which` gefunden werden (ignoriert also `/bin/java`, das als output mitgegeben wird):\
        `which java`
   - ggf. `$OPENCCG_HOME/bin` zu PATH hinzufügen

Um sich der Variablen zu vergewissern, kann deren Inhalt mit
 
    echo ${VARIABLE_NAME}

angezeigt werden (z.B. `echo $PATH`).
#### ccg2xml

OpenCCG verwendet ein Tool namens ccg2xml, um CCG-Grammatiken im moderneren DotCCG-Format in sein natives XML-Format zu übersetzen; dieses ist im Original-Download von OpenCCG allerdings unvollständig. Am einfachsten ist es, wenn Sie sich die Datei [ccg2xml.py](https://github.com/coli-saar/grammatikformalismen/blob/main/ccg2xml.py) aus dem Grammatikformalismen-Github herunterladen (Button "Download raw file" rechts oben) und die Datei ins bin-Verzeichnis von OpenCCG kopieren.


#### Testen

Jetzt müssten Sie in Ihrer Shell `ccg2xml` sowie `tccg` ausführen können; siehe das
   OpenCCG-Wiki unter ["The big payoff"](https://github.com/coli-saar/grammatikformalismen/wiki/VisCCG-Tutorial#the-big-payoff--testing-the-grammar)
   für mehr Informationen.

   
Auf meinem Computer (einem Mac) tun es die folgenden Befehle (`$` ist die Eingabeaufforderung):

```
$ tar xvf ~/Downloads/openccg-0.9.5.tar
$ export OPENCCG_HOME=/Users/koller/Documents/workspace/OpenCCG/openccg
$ export JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-15.jdk/Contents/Home
$ export PATH=$OPENCCG_HOME/bin:$PATH
```
#### Weitere Tipps zur Anwendung
- Um sich mit tccg etwas vertrauter zu machen, empfiehlt es sich sehr, das Parsen mit ein paar Einstellungen auszuführen. Generell gibt es in tccg Einstellungen, die sich durch Eingabe von `:h` zeigen lassen. Man kann sich Baumausgaben ausgeben lassen, indem man `:vison` aktiviert. Hilfreich ist es ebenso, sich Features mitanzeigen zu lassen: `:feats FN`. Letztlich, um alle Ausgaben zu bekommen, muss `:all` eingegeben werden.\
- In tccg können auch Teilableitungen angezeigt werden. Man braucht also nicht immer vollständige Eingaben geben, die zu 's' reduzieren.
- Einige nützliche Kommentare finden sich in `openccg/ccg-format-grammars/tiny/tiny.ccg`. Hier kann man sich Erklärungen direkt anhand einer Beispielgrammatik ansehen. 



