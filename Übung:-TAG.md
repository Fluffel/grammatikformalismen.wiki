
### Wichtiger Hinweis

Bitte beachten Sie die [allgemeinen Hinweise zu Grammatikentwicklungs-Aufgaben](https://github.com/coli-saar/grammatikformalismen/wiki/Grammatikentwicklungs%E2%80%90Aufgaben).


### Installation von Alto (20 Punkte)

Installieren Sie auf Ihrem Computer Java und laden Sie den [Alto-Parser](https://github.com/coli-saar/alto/releases/tag/2.3.6?authuser=0) herunter (Datei `alto-<version>-all.jar` 
in der aktuellsten Version). Lesen Sie die [Dokumentation](https://github.com/coli-saar/alto/wiki/Parsing-TAG-with-feature-structures-(tulipac)).

Parsen Sie mit der Grammatik [english.tag](https://github.com/coli-saar/alto/blob/master/examples/english.tag)
 aus der Doku die Sätze
"john likes every book" und "whom does mary like". Geben Sie als
Lösung dieser Aufgabe Screenshots der beiden Ableitungsbäume ab.

Hinweis: Alto unterscheidet beim Parsing Groß- und Kleinschreibung im Eingabesatz.
Die Grammatik english.tag hat einen Lexikoneintrag für "john", aber nicht für "John"; deshalb kann man
z.B. den Satz "John likes every book" nicht parsen.


### Deutsch (50 Punkte)

1. Schreiben Sie eine TAG-Grammatik für deutsche Verbzweitsätze mit
   Nominalphrasen, die aus Substantiven, Artikeln und Adjektiven
   aufgebaut sind. Ihre Grammatik soll intransitive, transitive und
   ditransitive Verben enthalten und sicherstellen, dass zwischen Verb,
   Substantiv und Adjektiven passende Kongruenz herrscht. Sie können
   sich auf Sätze in kanonischer Worstellung im Präsens mit (zunächst) definiten Nominalphrasen im
   Singular beschränken. 
  
   Einige Beispielsätze:
  
   - der Mann schläft
   - das blonde Mädchen isst das Käsebrot
   - die Frau gibt dem Mann das interessante Buch

2.   Erweitern Sie Ihre Grammatik um indefinite Nominalphrasen
  ("ein interessantes Buch"). Alle Adjektive und Substantive
  sollen sowohl in definiten als auch in indefiniten Nominalphrasen
  verwendet werden können.  

3. Erweitern Sie Ihre Grammatik so, dass sie auch Verberstsätze (=
  Fragen) und Verbletztsätze (= Nebensätze) in Präsens abdeckt. Die
  Nebensätze müssen nicht mit Hauptsätzen kombinierbar sein, d.h. es
  reicht, wenn die Grammatik einfach "dass der Mann schläft"
  akzeptiert. Nutzen Sie dabei Baumfamilien, um die Grammatik kompakt
  zu halten.
  
  

### Schweizerdeutsch (30 Punkte)

Schreiben Sie eine TAG-Grammatik für die schweizerdeutschen
Beispielsätze aus Shieber (1985). Ihre Grammatik soll die folgenden
Vorhersagen korrekt machen (die Sternchen bedeuten "dieser Satz ist ungrammatisch"):

mer em hans es huus hälfed aastriiche  
mer d chind es huus lönd aastriiche  
mer d chind em hans es huus lönd hälfe aastriiche  
\* mer es huus em hans hälfed aastriiche  
\* mer d chind es huus hälfed aastriiche  
\* mer d chind es huus lönd hälfe aastriiche

Achten Sie darauf, dass die Ableitungsbäume den einzelnen Verben die
korrekten Objekte zuweisen. Das Subjekt "mer" können Sie irgendwo
unterbringen; auch die konkreten Nichtterminalsymbole im abgeleiteten
Baum sollten vernünftig sein, sind mir aber weniger wichtig.

Sie brauchen im Idealfall genau zwei Elementarbäume für Verben,
geeignete Features für Kasus sowie geeignete
Nichtadjunktions-Constraints. Um die richtigen Elementarbäume zu
finden, sollten Sie sich überlegen, wo bei der Adjunktion eines
nächsten Verb-Baumes das neue Objekt und Verb zwischen die bisherigen
Objekte und Verben einsortiert werden müssen und an welcher Stelle Sie
dann einen Knoten für die folgende Adjunktion anbieten müssen.


