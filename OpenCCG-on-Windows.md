# **OpenCCG Windows :blush::**

1. Um OpenCCG verwenden zu können, werden Java und Anaconda benötigt.
   (Falls nicht schon geschehen, kann Anaconda hier heruntergeladen werden: https://www.anaconda.com/download/)
   

2. Als erstes müssen wir nun (wie in der Dokumentation zur CCG-Übung beschrieben) die Umgebungsvariablen setzten. Sollte dies in der Shell nicht funktionieren, lassen sich die Umgebungsvariablen auch über die Systemsteuerung einrichten. 
Klicke dazu auf **Systemsteuerung  --> System --> Erweiterte Systemeinstellungen --> Umgebungsvariablen**. 
Es sollte ein Fenster mit den Systemvariablen erscheinen. Auf `Neu` klicken und als **Namen der Variablen** `OPENCCG_HOME` eingeben. Bei **Wert der Variablen** den Pfad eingeben (in meinem Fall: C:\Users\hanna\openccg-0.9.5\openccg). 
In den Systemvariablen auf Path klicken und Bearbeiten auswählen. Es sollte sich ein neues Fenster öffnen. Dort `Neu` auswählen und `%OPENCCG_HOME%\bin` eingeben. Die beiden Schritte für `JAVA_HOME` wiederholen (falls nicht sowieso schon geschehen).

   Im Internet findet man auch zahlreiche Tutorials dazu :wink:, z.B.: https://www.youtube.com/watch?v=0y5SwMSBKNY&t=2s

3.	Anaconda Prompt öffnen und folgende Befehle eingeben:

        (base) C:\Users\hanna> conda create -n py27 python=2.7
        (base) C:\Users\hanna>conda activate py27
        (py27) C:\Users\hanna>python --version

      Dies sollte folgende Python Version ausgeben: 

        Python 2.7.18 :: Anaconda, Inc.

4.	 PLY installieren:

         (py27) C:\Users\hanna>pip install ply 

      Sollte nach dem Eingeben von ccg2xml eine Fehlermeldung angezeigt werden :woozy_face::

         (py27) C:\Users\hanna>ccg2xml
         Traceback (most recent call last):
           File "C:\Users\hanna\openccg-0.9.5\openccg/bin/ccg2xml.py", line 40, in <module>
             import lex, yacc
         ImportError: No module named lex

      Dokument ccg2xml.py öffnen und Zeile 40 (import lex, yacc) abändern zu:

         from ply import lex, yacc

5.	Ordner mit den Grammatiken öffnen:

        (py27) C:\Users\hanna> cd C:\Users\hanna\openccg-0.9.5\openccg\grammars

6.	Unterverzeichnis für die eigene Grammatik erstellen:

        (py27) C:\Users\hanna\openccg-0.9.5\openccg\grammars> mkdir tinytiny
        (py27) C:\Users\hanna\openccg-0.9.5\openccg\grammars>cd tinytiny

7.	 VisCCG Editor öffnen. (Theoretisch kann man die Grammatik auch mit einem Code Editor, z.B. Visual Studio Code, erstellen und als .ccg File speichern. Der VisCCG Editor bietet den Vorteil, dass man sich Kategorien einzeln ansehen kann und **Validate** das Debuggen erleichtert :smiley:):

         (py27) C:\Users\hanna\openccg-0.9.5\openccg\grammars\tinytiny>visccg

8.	Um eine Grammatik zu speichern, auf **File->Save As** klicken und den Namen der Grammatik z.B.''tinytiny.ccg'' eingeben.

9.	Um die benötigten XML-Files zu erstellen, folgenden Befehl (in Anaconda Prompt) verwenden:

        (py27) C:\Users\hanna\openccg-0.9.5\openccg\grammars\tinytiny>ccg2xml tinytiny.ccg

       Dies sollte Folgendes ausgeben:

        ccg2xml: Processing tinytiny.ccg
        Outputting XML file: .\tinytiny-lexicon.xml
        Outputting XML file: .\tinytiny-grammar.xml
        Outputting XML file: .\tinytiny-morph.xml
        Outputting XML file: .\tinytiny-rules.xml
        Outputting XML file: .\tinytiny-testbed.xml
        Outputting XML file: .\tinytiny-types.xml

       Wichtig ist, dass jedes Mal, wenn die Grammatik im Editor verändert wird, auch der Befehl ccg2xml nochmal ausgeführt werden muss, um überarbeitete XML-Files zu erstellen.

10.	Um die Grammatik zu laden, wird der Befehl tccg benötigt (ggfs. gefolgt vom Speicherort der Grammatik):

        (py27) C:\Users\hanna\openccg-0.9.5\openccg\grammars\tinytiny>tccg tinytiny-grammar.xml

       Folgendes sollte angezeigt werden:

        Loading grammar from URL: file:/C:/Users/hanna/openccg-0.9.5/openccg/grammars/tinytiny/tinytiny-grammar.xml
        Grammar 'tinytiny.ccg' loaded.

        Enter strings to parse.
        Type ':r' to realize selected reading of previous parse.
        Type ':h' for help on display options and ':q' to quit.
        You can use the tab key for command completion,
        Ctrl-P (prev) and Ctrl-N (next) to access the command history,
        and emacs-style control keys to edit the line.

11.	Jetzt kann die Grammatik getestet werden (einfach einen Satz eingeben, der geparst werden soll):

        tccg> the policeman sleeps
        2 parses found.

        Parse 1: s :
          @w2:action(sleeps ^
                     <E>pres ^
                     <Actor>(w1:person ^ policeman))
        tccg> :q
        Exiting tccg.

12.	Um (beispielsweise) das Testbed anzusehen, kann der folgende Befehl eingeben werden:

        (py27) C:\Users\hanna\openccg-0.9.5\openccg\grammars\tinytiny> ccg-test -norealization -g tinytiny-grammar.xml tinytiny-testbed.xml

      Dies liefert folgenden Output:

        Loading grammar from URL: file:/C:/Users/hanna/openccg-0.9.5/openccg/grammars/tinytiny/tinytiny-grammar.xml

        Loading: tinytiny-testbed

        Parse   Realize String
        -----   ------- ------
        (2)     -       the policeman sleeps
        ok      -       *the policemen sleeps
        (2)     -       the policemen sleep
        ok      -       *the policeman sleeps the peach

13. Es ist gut, sich einen Überblick über die veschiedenen Darstellung zu verschaffen. Dazu ist der Befehl `:h`hilfreich. Mit `:vison (FN)` werden die Ableitungen graphisch dargestellt. Hier hilft es einfach ein paar Befehle auszuprobieren 😄 .


14. Anmerkung: Um in Visccg mit Typeraising und Crossed-Composition arbeiten zu können, benötigt man folgende Regel in der Grammatik:

        rule{
            xcomp +-;
            typeraise - $;
        }



