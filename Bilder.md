Der Abschnitt Bilder versteht sich als technischer Abschnitt. Hier soll es nicht um Komposition oder Bearbeitung gehen sondern darum, Bilder in Dokumenten vernünftig einzusetzen.  
Aufgrund dessen lassen sich in diesem Kapitel auch deutlich mehr Vorgehensweisen finden, die als richtig oder falsch eingestuft werden können. 

## Aufbau
* [x] Do's & Dont's
  * [x] Strecken und Stauchen
  * [x] Verpixelt
* [x] Wann welchen Filetype verwenden?
  * [x] Filetypes und ihre Eigenschaften
* [x] DPI

## Ressourcen
* [Computer Graphics Programming: GKS — The Graphics Standard](https://books.google.de/books?hl=en&lr=&id=FcaqCAAAQBAJ&oi=fnd&pg=PA2&dq=raster+graphicsdefinition&ots=Auk4C-b4W2&sig=IISa5qVa6ORrR30hDVnB3Habx6k#v=onepage&q=raster%20graphicsdefinition&f=false)

## Do's & Dont's
Die in der Fehleranalyse am häufigsten festgestellten begangenen Fehler im Bezug auf Bilder waren Strecken & Stauchen von Bildern und das Hochskalieren von Bildern, was zu verpixelten Bildern führte (wow ist der Satz kacko). Diesen Fehlern kann sehr leicht vorgebeugt werden, jedoch lässt das Tool hier nicht allzu viel interaktiven Spielraum zu. Vermutlich wird es hier also um eine reine Lehreinheit gehen.

### Strecken & Stauchen
Gestreckte oder gestauchte Bilder sorgen beim Betrachter für einen unprofessionellen Eindruck und sollte daher vermieden werden.
Die Ursache für gestreckte oder gestauchte Bilder ist das Mißachten des Seitenverhältnisses, d.h. es wird nur eine Seite des Bildes verlängert/verkürzt und die andere bleibt unverändert. Die folgenden Beispiele geben einen Einblick in richtige und falsche Handhabung des Seitenverhältnisses.

![Seitenverhältnis Schmema](https://github.com/Plsr/praxisprojekt/blob/master/images/images/ratio-scheme.png?raw=true)
_Abb. 1: Obwohl das Bild verkleinert wurde, wurde das Seitenverhältnis von 4:3 beibehalten, das skalierte Bild ist nicht gestreckt oder gestaucht._


![Bild korrekt skaliert](https://github.com/Plsr/praxisprojekt/blob/master/images/images/ratio-right.png?raw=true)
_Abb. 2: Anwendung mit einem echten Bild._


![Bild falsch skaliert](https://github.com/Plsr/praxisprojekt/blob/master/images/images/ratio-wrong.png?raw=true)
_Abb.3: Falsche Anwendung, nur die lange Seite des Bildes wurde verändert, das skalierte Bild ist gestaucht._

#### Konkrete Anwendung
In den meisten Textverarbeitungsprogrammen sowie Grafikprogrammen ist die Anwendung denkbar simpel: Bei der Bearbeitung eines Bildes werden verschiedene Punkt angeboten, an denen das Bild verändert werden kann. Hier sollte immer eine der Eckpunkte verwendet werden, da dieser beide Kanten eines Bildes verändert.

![Anwendungsbeispiel Microsoft Word](https://github.com/Plsr/praxisprojekt/blob/master/images/images/image-word.png?raw=true)
_Abb. 4: Beispiel der Bildmanipulation in Microsoft Word._

Auch im Web ist die richtige Skalierung von Bildern leicht zu erreichen. Die CSS-Attribute `width` und `height` haben einen Standardwert von `auto`, alle Bilder werden also zunächst in Originalgröße angezeigt. Soll eine bestimmte Größe erreicht werden, kann entweder die `width` oder die `height` auf den gewünschten Wert gesetzt werden. Solange der jeweils andere Wert auf `auto` steht wird das Seitenverhältnis beibehalten.

**HTML:**
```html
<img src="images/landscape.jpg">
```

**CSS:**
```CSS
img {
  width: 400px;
  height: auto;
}
```

#### Eine gegebene Fläche ausfüllen
Die meisten Fehler bei der Skalierung passieren vermutlich dann, wenn ein Bild eine gegebene Fläche ausfüllen soll, die nicht das gleiche Seitenverhältnis hat wie das Bild. Das folgende Bild illustriert das Problem.

![Illustration des problems](https://github.com/Plsr/praxisprojekt/blob/master/images/images/problem-illustration.png?raw=true)

Die Lösung für dieses problem ist es, das Bild im richtigen Seitenverhältnis zu skalieren und dann zu beschneiden.

![Richtige Lösung](https://github.com/Plsr/praxisprojekt/blob/master/images/images/solution-cut.png?raw=true)

![Falsche Lösung](https://github.com/Plsr/praxisprojekt/blob/master/images/images/solution-skew.png?raw=true)

Im Web muss hier mit einem `background-image` gearbeitet werden.

**HTML:**
```html
<div class="bg-image"></div>
```

**CSS:**
```CSS
.bg-image {
  width: 300px;
  height: 400px;
  background-image: url("image/landscape.jpg");
  background-size: cover;
}
```

### Verpixelte Bilder
Bilder sind in der Regel verpixelt, weil sie größer als ihre Originalgröße skaliert wurden. Eine Skalierung nach unten macht dabei keine Probleme. Um zu verstehen, warum das so ist muss zunächst geklärt werden, wie Bitmap-Bilder funktionieren.

> Raster graphics — Definition 
Computer graphics in which a display image is composed of an array of pixels arranged in rows and columns. 

Das folgende Bild zeigt ein Beispiel dieses rasters:

![Raster Beispiel](https://github.com/Plsr/praxisprojekt/blob/master/images/images/raster.png?raw=true)

Beim skalieren dieses Bildes muss also eine neue Anzahl an Pixeln in diesem Raster erzeugt werden. Beim Skalieren ist dies kein Problem, da benachbarte Pixel zu einem neuen "verschmelzen" und aufgrund des kleineren Bildes kein Unterschied zu erkennen ist.  
Beim skalieren nach oben müssen aber neue Pixel ohne Datengrundlage erzeugt werden, was in der Regel zu größeren Pixeln führt und das Bild verpixelt wirken lässt.

Die Lösung ist hier also, Bilder nach Möglichkeit nicht größer zu skalieren als ihre Originalgröße.

## Dateiformate
Generell haben die verschiedenen Bildformate auch verschiedene Vor- und Nachteile. Im Zuge dieses Tools, das ein grundlegend solide visuelle Gestaltung garantieren soll werden jedoch nur die drastischsten dieser Vor- und Nachteile erwähnt. So können sich die verschiedenen Dateiformate in Bezug auf Größe und Qualität unterscheiden, dies soll jedoch nur in Extremfällen erwähnt werden, oder anders gesagt: Die perfekte Optimierung von Bilder in ihrer Größe wird hier vernachlässigt.

### JPEG
JPEG ist häufig das Go-To Format für Bilder. Daran ist generell auch nichts auszusetzen. Lässt man Optimierungen außer acht kann dazu geraten werden, JPEG zu nutzen solange man keine besondern Features (wie z.B. Transparenzen oder Skalierung) benötigt.

### PNG
Sollte genutzt werden, wenn man transparente Hintergründe benötigt.

### SVG
Kann ebenfalls verwendet werden, wenn transparente Hintergründe benötigt werden. Lässt sich als Vektorformat außerdem ohne Verluste nach oben oder unten Skalieren.

### GIF
Kann generell bei Animationen oder großen, einfarbigen Flächen verwendet werden. Für transparente Hintergründe weniger gut geeignet als PNG und SVG

## DPI
Der Begriff DPI (Dots per Inch) wird insbesondere in zwei Bereichen wichtig:  
* Hochauflösende Displays (z.B. Retina)
* Print (vor allem Plakate)

Das Tool soll hier keine Schritt für Schritt Anleitung geben, wie in den beiden Fällen zu verfahren ist, sondern eher eine erinnernde Funktion übernehmen und dan Nutzer darauf hinweisen, dass in diesen Beiden Fällen die Bilder in einer ausreichend großen Auflösung vorliegen müssen.