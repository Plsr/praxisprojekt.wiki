```
TODO:
- So schreiben, dass es als Doku abgegeben werden kann
- Beleg finden, dass das Menschliche Gehirn geordnete Dinge lieber mag
- Beispiele von Grid Systems zeigen
- Skizzen machen
```

```
NOTES:
Der Benutzer braucht einen Ratgeber, welches Grid System für seine Zwecke nützlich ist und einen Ratgeber, wie und welche vorgefertigten Systeme er nutzen kann.
```

## Ressourcen
* [Making and Breaking the Grid: A Graphic Design Layout Workshop](https://books.google.de/books?hl=en&lr=&id=gmVlWKlwrRwC&oi=fnd&pg=PT6&dq=design+grid+psychology&ots=PoMI3XnhKS&sig=VqEHvyUIGqhMWtUe4ikGARe1LH0#v=onepage&q&f=false)
* [Superior pattern processing is the essence of the evolved human brain](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4141622/)


## Herleitung
Obwohl dieses Kapitel "Layout" heißt und der Begriff Layout ein weites Spektrum abdeckt, soll es hier vorwiegend um das "gesamte" Layout eines Artefakts gehen, also vorwiegend Grid Systems. Eine detailliertere Methode, die z.B. auch Abstände von Elementen zueinander berücksichtigt soll dann im nächten Kapitel thematisiert werden.
Grid Systems sind sowohl für den Designer als auch für die späteren Nutzer des Artefaktes von Vorteil. Hier sollte uach auf die Eigenschaft des Menschlichen gehirns hingewiesen werden, überall nach Mustern zu suchen. Vielleicht kann auch ein Querverweis zur Architektur gemacht werden, in der schon lange mit Grid Systems gearbeitet wird.  
Grid Systems helfen also dem Designer, Inhalte in eine geordnete und sytematische Form zu bringen, was wiederum dem Nutzer später hilft, sich mit diesen Inhalten auseinander zu setzen. Außerdem befindet das menschliche Gehirn geordnete Dinge als angenehm [Beleg erfoderlich].

## Grid Systems im Web

### Ressourcen
* [gridpak](http://gridpak.com/#)
* [960px Grid](http://960.gs/)
* [1200px Grid](https://1200px.com/)
* [Bootstrap](http://getbootstrap.com/2.3.2/index.html)
* [Dead Simple Grid](https://github.com/mourner/dead-simple-grid)
* [Bourbon Neat](http://neat.bourbon.io/)
* [Foundation](http://foundation.zurb.com/)

### Evaluation

#### [gridpak](http://gridpak.com/#)
Geeignet, um eigene Grid Systems zu erstellen. Sehr simpel, da nur drei Werte verändert werden müssen (plus Option zum Anlegen von Breakpoints).  
**Output:** Verschiedene CSS und JS Files und das Grid System als png.

#### [960px Grid](http://960.gs/)
Festes Grid, keine individuellen Einstellungen mehr Möglich. Immer 960px breit.  
**Output:** Verschiedene CSS Dateien sowie vorlagen für *sehr* viele Grafikprogramme.

#### [1200px Grid](https://1200px.com/)
Aufbauend auf dem 960px Grid, aber 1200px breit. Außerdem in allen Werten anpassbar.  
**Output:** CSS Dateien oder Photoshop/Illustrator Files.

#### [Bootstrap](http://getbootstrap.com/2.3.2/index.html)
Sehr flexibel und anpassbar, allerdings nur, wenn es im Web verwendet wird, einbindung in HTML/CSS also Pflicht.  
**Output:** Website.

#### [Dead Simple Grid](https://github.com/mourner/dead-simple-grid)
Ähnlich wie Bootstrap aber sehr viel simpler. Flexibel anpassbar, aber auch nur für HTML/CSS geeignet.  
**Output:** Website.

#### [Bourbon Neat](http://neat.bourbon.io/)
Ähnlich wie Bootstrap & Dead Simple Grid aber deutlich komplexer, da es zwingen über einen CSS-Präprozessor eingebunden werden muss. Flexibel anpassbar, aber auch nur für HTML/CSS geeignet.  
**Output:** Website.

#### [Foundation](http://foundation.zurb.com/)
Ähnlich wie Bootstrap. Flexibel anpassbar, aber auch nur für HTML/CSS geeignet.  
**Output:** Website.


## Grid Systems auf nativen Plattformen

### Ressourcen
* [iOS Human Interface Guidelines](https://developer.apple.com/ios/human-interface-guidelines/)
* [Material Design Guidelines](https://material.google.com/)

### Herleitung
Zunächst soll hier spezifiziert werden, was mit "nativen plattformen" gemeint ist. Generell beschreibt der Begriff jede Art von Betriebssystem. Im Rahmen dieses Projektes soll er jedoch die Mobilen Plattformen beschreiben und hier auch nur die größten: iOS und Android. Im Hochschulkontext spielt vor allem das Betreibssytem Android eine große Rolle, das dieses in vielen Fächern verwendet wird.  
Dieser Abschnitt beschäftigt sich damit, ob und in welcher Form in diesen Bereich Grid Systems oder andere Vorgaben zum Layout spezifiziert sind.

### iOS
Grid Systems für iOS sind nicht sehr verbreitet, wenn überhaupt werden sie von Interface Designern genutzt. Da die Zielgruppe dieses Tools aber auf keinen Fall Interface-Designer sind sollte das Grid System sich direkt in das Entwickeln der Anwendung integrieren.  
Hier sollte das Storyboard genannt werden, das in Xcode integriert ist. Hier sind alle UI-Elemente von iOS vorhanden und durch die eingebauten Hilfslinien können diese auch zuverlässig gesetzt werden.  
Das Tool sollte auf diesen Zustand hinweisen und maximal noch einige wichtige Punkte aus den Human Interface Guidelines wiederholen.

### Android
Für Android gesteltet sich das finden von layouts generll als schwieriger, da der in Android Studio inkludierte Visuelle Editor deutlich weniger intuitiv ist als bei Xcode. Das Interface wird hier außerdem deutlich häufiger in Code-Form (XML) geschrieben, als durch einen visuellen Editor erzeugt. Die Fehleranfälligkeit ist daher besonders hoch.  
In den [Material Design Guidelines](https://material.google.com/layout/metrics-keylines.html#metrics-keylines-baseline-grids) wird generell ein 8dp Square Grid verwendet. Das heißt, der Abstand von allen Elementen nach außen beträgt mindestens 8dp. Für alle UI-Elemente sind jedoch auch andere Abstände ineinander angegeben, auf die verwiesen werden sollte.  
Für alle Elemente und Endgeräte sind Illustrator-Vorlagen vorhanden. Wie nützlich diese für die Zielgruppe dieses Tools sind, muss noch validiert werden.

### ToDo
* [ ] Maximale anzahl an Collumns schon vorher festlegen
* [ ] Grid System muss im Einklang mit den jeweiligen Guidelines stehen


## Grid Systems für Print

### Herleitung
Generell sind Grid Systeme auch im Print-Bereich sehr verbreite und finden dort sogar ihren Ursprung. Sie unterscheiden sich aber durchaus von Grid-Systemen, wie man sie im Web-Bereich verwendet, als Beispiel wäre hier der Satzspiegel zu nennen, der in seiner Funktion auch ein Grid-System ist.  
Welche Grid-Systems vorgeschalgen werden sollten hangt hier aber auch stark von der verwendeten Software ab, so ist in Adobe Illustartor ein Grid-System expliziter dargestellt als beispielsweise in Microsoft Word. Es stellt sich also die Frage, ob explizite Systeme empfohlen werden sollen oder nur generelle Richtlinien und Tipps gegeben werden sollten.

### Mögliche Grids
Es sollte mindestens darauf geachtet werden, dass der Außenabstand zu allen Seiten konsistent ist (die meisten Textsatz-Programme mach das auch automatisch). Weiterhin kann eine Anzahl an Columns erstellt werden, wie viele davon sinnvoll sind hängt von der Größe ab, für die gestaltet werden soll (diese müsste bekannt sein).

### Berechnungen
Die simpelste mögliche Berechnung bezieht sich auf die gesamte Breite es Dokumentes (unter Umstände muss hier die Breite durch die kürzeste Kante ersetzt werden). Angenommen, wir gestalten für ein DIN A4 Blatt mit einer Breite von 595px wäre die folgende Berechnung möglich:  
```
Kürzeste Kante: 595px
Ansatz: 595px / 10 = 59,5
Runden zum nächsten ganzen Zehner: 60px
```
Der Außenabstand würde also 60px betragen. Das folgende Bild zeigt ein DIN A4 Dokument mit den errechneten Abständen:  
![60px Margin](https://github.com/Plsr/praxisprojekt/blob/master/images/layout/A4%201%20Col.png?raw=true)  
Sollte ein layout mit mehr als einer Spalte gewünscht sein, kann der Abstand zwischen ihnen ebenfalls über den errechneten Außenabstand errechent werden:  
```
Errechneter Außenabstand: 60px
Innernabstand: 60px / 2 = 30px
```
Das folgende Bild zeigt einen zweispaltigen Text mit den errechenten Abständen (außen und innen):  
![2 Columns](https://github.com/Plsr/praxisprojekt/blob/master/images/layout/A4%202%20Col.png?raw=true)

Als erste Ansatz scheint diese Rechnung recht gut zu funktionieren.

### ToDo
* [ ] Reicht schon eine Empfehlung, dass alles am Rand aligned sein sollte?
* [ ] Gibt es (änhlich wie bei Briefen) DIN-Normen, nach denen man sich richten kann?
* [ ] Berechnungsgrundlage für Abstände?

## ToDo
* [ ] Wissenschaftliche Wichtigkeit belegen?
* [ ] Generell erklären, was ein Grid ist?
* [ ] Tool oder System finden (oder bauen), das Plattformunabhängig ist
