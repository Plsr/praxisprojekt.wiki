Diese Kapitel vermischt sich inhaltlich stark mit Themengebieten aus der Mensch-Computer-Interaktion, vor allem in der theoretischen Herleitung. Trotzdem sind es im Bereich der interaktiven Elemente am Ende visuelle Elemente, die gestaltet werden müssen, um eine gute Benutzerfreundlichkeit zu bieten. Die theoretische Herleitung ist zwar notwendig, soll aber möglichst gering gehalten werden.

## Aufbau
* [ ] Generell zu beachten
  * [x] Kennzeichnen von interaktiven Elementen
  * [ ] Benutzbarkeit von interaktiven Elementen
* [ ] Buttons
* [ ] Andere Elemente
  * [ ] Input
  * [ ] Select & Radio
  * [ ] Dropdown
  * [ ] Link

## Ressourcen

### Generell zu beachten
* [Designing for Easy Interaction](http://alistapart.com/article/designing-for-easy-interaction)
* [Human Computer Interaction](https://www.researchgate.net/profile/Alan_Dix/publication/224927543_Human-Computer_Interaction/links/02e7e51a84759ab04d000000.pdf)
* [Touch Key Design for Target Selection on a Mobile Phone](https://pdfs.semanticscholar.org/f05e/6a13836b03a2f2940c28084811577d8d99c8.pdf)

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