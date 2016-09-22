Diese Kapitel vermischt sich inhaltlich stark mit Themengebieten aus der Mensch-Computer-Interaktion, vor allem in der theoretischen Herleitung. Trotzdem sind es im Bereich der interaktiven Elemente am Ende visuelle Elemente, die gestaltet werden müssen, um eine gute Benutzerfreundlichkeit zu bieten. Die theoretische Herleitung ist zwar notwendig, soll aber möglichst gering gehalten werden.

## Aufbau
* [x] Generell zu beachten
  * [x] Kennzeichnen von interaktiven Elementen
  * [x] Benutzbarkeit von interaktiven Elementen
* [ ] Elemente
  * [x] Buttons
  * [x] Text Fields
  * [x] Select & Radio
  * [ ] Link

## Ressourcen

### Generell zu beachten
* [Designing for Easy Interaction](http://alistapart.com/article/designing-for-easy-interaction)
* [Human Computer Interaction](https://www.researchgate.net/profile/Alan_Dix/publication/224927543_Human-Computer_Interaction/links/02e7e51a84759ab04d000000.pdf)
* [Touch Key Design for Target Selection on a Mobile Phone](https://pdfs.semanticscholar.org/f05e/6a13836b03a2f2940c28084811577d8d99c8.pdf)
* [Guidelines for Visualizing Links](https://www.nngroup.com/articles/guidelines-for-visualizing-links/)

## Generell zu beachten

### Kennzeichnen von interaktiven Elementen
Laut den von Dix angesprochenen _Universal Design Principles_ sollte ein System dem User so viel Feedback wie möglich geben:

>It should provide prompting and feedback as far as possible. 

Hierzu gehört auch, dem User deutlich zu kommunizieren, welche Elemente interaktive sind, also eine Aktion auslösen und welche nicht.

Für die meisten interaktiven Elemente gibt es einige Grundregeln und best practices, die sich in jedem dieser Elemente wiederfinden. Darauf aufbauen werden sie dann für die aktuelle Gestaltung angepasst (Beispiele hierfür finden sich in den einzelnen Unterkapiteln zu den Elementen).  
Generell sollte das Rad hier nicht neu erfunden werden, das Tool sollte einen kurzen Überblick über die wichtigsten Pitfall bei den verschiedenen Elementen geben und Vorschläge zur Anpassbarkeit an das Design liefern.

### Benutzbarkeit von interaktiven Elementen
Einer der wichtigsten (wenn auch nicht der einzige) Faktor, der sich auf die Benutzbarkeit von interaktiven Elementen auswirkt, ist ihre Größe (vor allem auf mobilen Devices).  
Während sich mit der Maus auch kleine Bereiche gezielt auswählen lassen ist die mit einem Finger nicht ohne weiteres möglich. 

Eine Studie Park, Han, Park, Cho belegt, dass die Fehlerrate bei kleineren Elementen deutlich ansteigt:

> Small touch keys have poor performance in terms of the success rate and the number of errors according to the results. 

Für die exakte Größe von Elementen gibt es keine genaue Zahl. [Apple](https://developer.apple.com/ios/human-interface-guidelines/visual-design/layout/) empfiehlt hier einen Touch-Bereich von mindestens 44pt x 44pt, [Google](https://developers.google.com/speed/docs/insights/SizeTapTargetsAppropriately) spricht von 48px im CSS und auch [Microsoft](https://msdn.microsoft.com/en-us/windows/uwp/input-and-devices/guidelines-for-targeting) empfiehlt 40px. Hieran kann sich das Tool in seiner Empfehlung also orientieren.

## Elemente

### Buttons
Wie viele der interaktiven Elemente stellen Buttons eine Metapher dar:

> These regions are referred to as buttons because they are purposely made to resemble the push buttons you would find on control panel.

Weiterhin bilden Buttons eine abgetrennte Region im Interface. Buttons führen nur eine Aktion aus, diese ist durch einen Text und/oder ein Icon repräsentiert. Klassische Button bestehen also aus einem Vordergrund mit Text und/oder Icon und einem Hintergrund. In manchen Betriebssystemen (z.B. den neuere Versionen von iOS) können Buttons auch nur als Text auftreten. Der Hintergrund ist dann nicht mehr sichtbar, jedoch bleibt die Click-Area gleich. Weiterhin gibt es Versionen, bei denen der Hintergrund transparent ist und nur die Abgrenzungen des Buttons markiert werden.    
Es bietet sich an, Buttons (und auch andere Elemente) mit der Akzentfarbe zu kennzeichnen.

#### Android
```
TODO:
[ ] Was genau ist Ziel dieses Abschnittes?
```

Die Material Design Guidelines spezifizieren 3 unterschiedliche Versionen von Buttons:  
 1. Floating Action Buttons  
 2. Raised Button  
 3. Flat Button  

_[Floating Action Button](https://material.google.com/components/buttons-floating-action-button.html#)_  
Pro Screen gibt es maximal einen Floating Action Button. Der Floating Action Button repräsentiert die auf dem Screen am häufigsten verwendete Aktion. Floating Action Buttons sollten nur "positive" Aktionen repräsentieren.  
Der Button ist in der Regel 56dp x 56dp groß, rund, ist nur mit einem Icon (in der Größe 24dp x 24dp) beschriftet und hat einen Schatten (deswegen auch "Floating"). Als Farbe bietet sich die gewählte Akzentfarbe an. Bei einer Interaktion wird er dunkler und sein Schatten entfernt sich ein Stück nach unten (er schwebt nach der Metapher also höher).

![Floating Action Buttons Maße](https://github.com/Plsr/praxisprojekt/blob/master/images/elements/FAB/FAB-Measurements.png?raw=true)

Mit den vom User zuvor ausgewählten Farben können der Normale und der Gedrückte Zustand des Buttons sehr simpel dargestellt werden. Der Schatten wird hier nicht mit dargestellt, da es für diesen eine Funktion zur Berechnung in der Android Library gibt und genaue Daten nicht bekannt sind. Das nachfolgende Bild zeigt die Färbung am Beispiel der Akzentfarbe Pink auf.

![Floating Action Button Farbe](https://github.com/Plsr/praxisprojekt/blob/master/images/elements/FAB/FAB-Colors.png?raw=true)

_[Raised Buttons](https://material.google.com/components/buttons.html#buttons-raised-buttons)_  
Raised Buttons sollten genutzt werden, um Interaktivität auf einem Screen deutlich zu machen. Sie sollten immer dann genutzt werden, wenn der Anwendungsfall nicht für einen Floating Action Button oder Flat Buttons spricht.  
Raised Buttons sind mindestens 88dp breit, 36dp hoch, haben einen Corner-Radius von 2dp und ihre Labels sind immer groß geschrieben. Ihr Verhalten bei Interaktion ist ähnlich dem von Floating Action Buttons, sie werden dunkler und schweben höher.  
Sie lassen sich genau so einfärben, wie es beim Floating Action Button der Fall ist.

_[Flat Buttons](https://material.google.com/components/buttons.html#buttons-flat-buttons)_  
Flat Buttons werden inline für nicht sehr prominente Aktionen und in Dialogen verwendet. Inline Buttons bestehen zunächst nur aus farbiger Schrift und haben keinen Hintergrund. Bei Interaktion füllen sie sich mit Farbe. Sie haben die folgenden Maße:  
* Höhe: 36dp (48dp touch target)
* Weite: mindestens 88dp
* Horizontaler Innenabstand: 8dp
* Horizontaler Außenabstand: 8dp

#### iOS
Die Human Interface Guidelines sind im bezug auf die visuelle Gestaltung von Buttons deutlich weniger explizit als die Material Design Guidelines und beziehen sich eher auf die verwendung der verschiedenen Button-Typen. Die Guidelines lassen es dem Entwickler offen, komplett eigene Buttons zu gestalten:  

> You can also design fully custom buttons.

Hier soll trotzdem zum Einen auf die System Buttons und zum anderen auf die anderen vorgestellten Buttons eingegangen werden. Weiterhin gilt für die Custom Buttons das schon oben genannte Prinzip der Verwundung der Akzentfarbe als Farbe für die Buttons.

_System Buttons_  
In der Regel haben System Buttons weder einen Rahmen noch einen Hintergrund und bestehen lediglich aus farbiger Schrift. Rahmen oder Hintergrund können bei Bedarf aber genutzt werden. Die Textfarbe sollte hier die für die App gewählte Akzentfarbe sein.

_Andere Buttons_  
Die Guidelines spezifizieren noch drei andere Typen von Buttons, die sich zwar in ihrem Einsatzgebiet unterscheiden, jedoch kaum in ihrer visuellen Gestaltung. Alle bestehen aus einem runden Rahmen mit einem Icon in der Mitte und sind in der Akzentfarbe gefärbt.

### Text Fields
Viele der Ansprüche an Buttons treffen auch auf Text Fields zu. Zwar dienen sie dem annehmen von User Input, trotzdem sollten sie ein ausreichend großes Touch Target darstellen.  
Abstrakt betrachtet stellen Inputs einen Bereich dar, in dem der User Daten eingeben kann. Dieser Bereich wird klar abgetrennt, häufig mit einem erklärenden Label versehen und zeigt falsche Angaben direkt an. In der expliziten Gestaltung unterscheiden sich Web, Android und iOS jedoch.

#### Web
Im Web wird ein Text Field über ein `input`-Element mit dem type `text` erstellt. Eine Simple Umsetzung eines Text Fields mit erklärendem Label sähe wie folgt aus: 

``` html
<input name="firstname" placeholder="First name" type="text"></input>
```

Alternativ kann statt dem Placholder auch ein Label außerhalb des input fields vergeben werden:

``` html
<label for="firstname">First name</label>
<input name="firstname" type="text"></input>
```

Interagiert der User mit dem Text Field wird ein blinkender Cursor im Inneren platziert und der Rand des Elements färbt sich blau. Das Element lässt sich beliebig anpassen, so könnte zum Beispiel die Akzentfarbe im Focus State genutzt werden, jedoch ist auch das Standardverhalten benutzbar.

![Verschiedene Text Fields im Web](https://github.com/Plsr/praxisprojekt/blob/master/images/elements/TextFields/TextFields-Web.png?raw=true)

#### Android
Unter Android sind die input fields abstrahierter und besehen nur aus einem Label und einem Divider (einem horizontalen Strich). Bei Aktivierung floatet das Label nach oben und wird kleiner und der Divider färbt sich. Für die Färbung würde sich auch hier die zuvor gewählte Akzentfarbe anbieten.  
Hier muss außerdem getestet werden, ob das Text field mit der gewählten Akzentfarbe funktioniert, wenn der Hintergrund in der Hauptfarbe gefärbt ist.

#### iOS
Unter iOS ist wenig für die visuelle Gestaltung spezifiziert, aber auch hier bestehen die Text Fields aus einem Label und einem Divider. Die Text Fields passen sich visuell nicht an die Akzentfarbe an und können aus Xcode übernommen werden.

### Select & Radio
Select und Radio Buttons unterscheiden sich sowohl in ihrem Aussehen, als auch in ihrer Funktionsweise. Radio Buttons werden genutzt um genau eine aus vielen Optionen auszuwählen, Select oder Checkboxes um beliebig viele aus vielen Optionen zu wählen. Radio Buttons sind auf allen Plattformen rund, Checkboxes eckig und werden mit einem Haken befüllt, wenn sie aktiviert sind. Auf allen Plattformen gibt es vorgefertigte Lösungen, mit denen gearbeitet werden kann.

### Links
Links sollten generell durch eine andere Farbe und eine Unterstreichung gekennzeichnet werden: 

> To maximize the perceived affordance of clickability, color and underline the link text. Users shouldn't have to guess or scrub the page to find out where they can click.

Als Farbe bietet sich auch hier die Akzentfarbe an.