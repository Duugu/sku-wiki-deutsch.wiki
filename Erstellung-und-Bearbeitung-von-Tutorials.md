Dieser Guide ist nur für Tutorial-Autoren gedacht. Für Tutorial-Benutzer ist er uninteressant. Die Verwendung von Tutorials ist selbsterklärend.

## Funktionsweise von Tutorials
Ein Tutorial ist eine fest definierte Folge aus beliebig vielen Schritten. In jedem dieser Schritte bekommt der Spieler Informationen und Anweisungen. Diese Anweisungen soll er dann ausführen. Beispiel: "Nimm den Questgeber vor dir ins Ziel, um deine erste Quest anzunehmen. Drücke dazu STRG + SHIFT + TAB. Das Tutorial erkennt, wenn der Spieler alle Aktivitäten aus dem aktuellen Schritt ausgeführt hat. Sobald das der Fall ist, spielt es ein Erfolgsgeräusch ab. Dann kann der Spieler mit einer Tastenkombination zum nächsten Schritt wechseln. Er hört dann die Anweisungen des nächsten Schrittes, führt sie aus, geht zum nächsten Schritt, und so weiter. Ein Tutorial geht immer erst dann weiter, wenn die Bedingungen bzw. Anweisungen des aktuellen Schrittes erfüllt sind.

Probier jetzt erstmal ein Tutorial aus, um dir einen Eindruck zu verschaffen. Es gibt mindestens ein Demo-Tutorial, dass das Sku-Addon bereits mitbringt. Es ist für Menschen Krieger gedacht. Erstelle dir auf einem beliebigen Server einen neuen Menschen Krieger, um den den Ablauf anzusehen oder anzuhören. Es muss ein Menschen Krieger sein. Mit diesem wird dir das Tutorial automatisch vorgeschlagen. Das Demo-Tutorial ist kurz und hat nur 8 Schritte. Es dient nur als Demonstration.

## So erstellst du ein Tutorial

Deine Arbeit bei der Erstellung von Tutorials besteht darin, die einzelnen Schritte zu definieren. Dazu kannst du unter Anderem einen Starttext festlegen. Dass ist der Text, den der Spieler hört, wenn er zum entsprechenden Tutorial-Schritt kommt (im Beispiel oben "Drücke STRG + SHIFT + TAB, um den NPC ins Ziel zu nehmen"). Außerdem musst du einen oder mehrere "Auslöser" für jeden Schritt definieren. Auslöser sind Bedingungen, die erfüllt sein müssen, damit der Spieler zum nächsten Tutorial-Schritt wechseln kann. In unserem Beispiel könnte der Auslöser zum Beispiel "der Spieler hat STRG + SHIFT + TAB gedrückt" sein. Oder "der Spieler hat das Ziel gewechselt". Diese zwei Elemente, Startext und Auslöser, musst du für jeden einzelnen Schritt des Tutorials festlegen. Außerdem kannst du noch ein paar weitere Einstellungen vornehmen, zu denen wir später kommen.
Schritt für Schritt geht das so:

Du öffnest das Menü "Abenteuerführer > Tutorials". Dort gibt es zwei Untermenüs. "Tutorial liste" ist für die Spieler. Dort finden Sie alle verfügbaren Tutorials und können diese verwenden. "Tutorial Editor" ist für Autoren. Dort erstellst du neue Tutorials. Wähle also "Abenteuerführer > Tutorials > Tutorial Editor" aus. In diesem Menü findest du die folgenden Optionen:
-	Neu: Ein neues Tutorial erstellen
-	Vorhandene: Bestehende Tutorials bearbeiten
-	Import: Ein Tutorial importieren (das funktioniert wie bei Auren – du kannst Tutorials exportieren und importieren, um diese weiterzugeben)

Lass uns erstmal testweise ein neues Tutorial erstellen. Geh zu "Abenteuerführer > Tutorials > Tutorial Editor > Neu" und drücke ENTER. Es öffnet sich ein Eingabefenster. Dort gibst du den Namen für dein neue Tutorial ein. Dieser Name wir später auch den Spielern angezeigt, die das Tutorial verwenden.

Danach bist du wieder bei "Tutorial Editor". Sieh dir jetzt "Abenteuerführer > Tutorials > Tutorial Editor > Vorhandene" an, um an dem neuen Tutorial zu arbeiten. Dort findest du eine Liste aller bestehenden Tutorials. Tutorials können an zwei Orten gespeichert sein. Es gibt Sku-Standard-Tutorials. Diese werden mit dem Sku Addon geliefert. Sie sind immer da und sie sind schreibgeschützt. Vor solchen Addons steht in der Liste "Sku". Und es gibt deine eigenen Tutorials. Diese werden in deinem lokalen Sku-Profil gespeichert und du kannst sie bearbeiten. Vor deinen Tutorials steht "Custom". In der Liste sollte dein neues Tutorial mit "Custom" davor auftauchen. Geh dort einmal nach rechts, um zu sehen, was du mit deinem neuen Tutorial machen kannst.

Der erste Menüpunkt lautet "Schritte". Den sehen wir uns jetzt an. Die restlichen Menüpunkt werden später besprochen. Unter Schritte findest du alle oben beschriebenen Schritte deines Tutorials. Wie bereits erwähnt, hat jeder Schritt einen Starttext, und mindestens einen Auslöser. Geh auf "Schritte" nach rechts, um einen ersten Schritt zu erstellen.
Es gibt nur die Option "Neu". Drücke dort ENTER, um die Schritt-Erstellung zu starten. Es geht ein Fenster auf, in dem du den Schrittnamen eingeben musst. Dieser Name wird den Spielern nicht angezeigt. Er ist nur für dich sichtbar und dient dazu den Überblick über die Schritte zu behalten. Wenn der Spieler in diesem Schritt beispielsweise einen NPC ins Ziel nehmen soll, dann wäre ein guter Schrittname: "NPC ins Ziel nehmen". Gibt also einen vernünftigen Namen ein und drücke ENTER.

Jetzt hast du den ersten Schritt erstellt, und stehst wieder auf dem "Schritte" Menü. Geh nach rechts in die Liste der Schritte. Der erste Punkt ist wieder "Neu". Geh jetzt aber nach unten. Du findest dort seinen ersten, neu erstellten Schritt.

Der Schritt is bisher leer. Er hat außer seinem Titel nichts. Du musst jetzt für den Schritt den Starttext (was der Spieler hört) und den bzw. die Auslöser (was er machen soll) festlegen. Geh auf dem Schritt nach rechts, um ihn zu konfigurieren.

Unter jedem Schritt sind die ersten beiden Menüoptionen "Starttext" und "Auslöser". Lege zuerst einen Starttext fest. Geh auf "Starttext" nach rechts zu "Text eingeben" und drücke ENTER. Gib dann den Text ein, den der Benutzer beim Beginn dieses Schrittes hören soll. Beispiel "Du musst jetzt den NPC vor dir ins Ziel nehmen. Drücke dazu STRG + SHIFT + TAB."
Wenn du das erledigt hast, gehe einen Menüpunkt runter zu "Auslöser". Geh dort nach rechts, um einen neuen Auslöser für diesen Schritt zu erstellen. Der zweite Punkt dort ist "Neu". Über diesen Punkt fügst du einen neuen Auslöser zum Schritt hinzu. Ein Auslöser ist eine Bedingung. Sie besteht aus zwei Teilen. Dem zu prüfenden Element, und dem Wert gegen das du das Element prüfen möchtest. Bei einem neuen Auslöser musst du zuerst das Element auswählen. Was du prüfen möchtest.

Geh auf "Neu" nach rechts. Du findest eine ziemlich lange Liste mit allen Elementen, gegen die du prüfen kannst. Das können Fenster im Spiel sein, oder Ereignisse, oder Textteile der Sprachausgabe, oder der Namen deines Ziels, oder jede Menge andere Dinge sein. Wir wollen mit unserem Auslöser feststellen, ob der Spieler den NPC ins Ziel genomen hat. Dazu gibt es ein Spielereignis. Gehe in der Liste daher runter bis zu "Spiel Event". Geh dort nach rechts, um einen Wert auszuwählen, gegen den du das Ereignis prüfen möchtst. Du findest eine Liste aller Spielereignisse. Geh zum Eintrag "Spielerziel geändert". Die Liste ist sehr lang. Sie ist filterbar. Filtere nach "ziel", um den Eintrag "Spielerziel geändert" schneller zu finden. Jetzt haben wir ein Element (Spielereignis) und einen Wert "Spielerziel geändert") ausgewählt. Drücke ENTER, um den Auslöser zu erstellen.
Du landest im Schritt-Menü auf Auslöser. Geh erneut nach rechts. Geh jetzt runter. Dort findest du den Menüeintrag "Neu", über den du jetzt weitere Auslöser erstellen könntest. Geh aber stattdessen weiter runter. Da kommt dann dein erster erstellter Auslöser "1 Spiel Event: Spielerziel geändert".

So, das war's schon die Erstellung unseres ersten, extrem einfachen, Tutorials mit nur einem einzigen Schritt. Wir haben ein neues Tutorial mit einem für die Spieler sichbaren Namen erstellt. Wir haben darin einen Schritt mit einem nur für uns sichtbaren Titel erstellt. Und wir haben in dem Schritt einen Starttext definiert, der den Spielern vorgelesen wird, sowie einen Auslöser, der zutreffen muss, bevor der Spieler zum nächsten Schritt gehen kann.

Jetzt würdest du beliebig viele weitere Schritte erstellen. Außerdem würdest du noch ein paar andere Eigenschaften festlegen. Wenn du damit fertig bist, findest du das neue Tutorial unter "Abenteuerführer > Tutorials > Tutorial Liste > Custom" und kannst es dort starten.

Es ist aber in deinem lokalen Profil gespeichert und steht somit nur dir zur Verfügung. Wenn du es anderen zu Verfügung stellen möchtest, musst du das Tutorial exportieren. Geh zu "Abenteuerführer > Tutorials > Tutorial Editor > Vorhandene" und zu deinem Tutorial. Geh dann nach rechts und unter zu "Exportieren" und drücke ENTER. Kopiere die Daten. Füge sie außerhalb des Spiels in eine Textdatei ein.

Die Textdatei kannst du an andere Spieler oder an das Sku-Team weitergeben. Andere Spieler können dein Tutorial über die Textdatei importieren. Dazu gehen sie einfach zu "Abenteuerführer > Tutorials > Tutorial Editor > Import". Oder das Sku-Team kann dein Tutorial fest in das Addon einbauen. Dann steht es für alle ohne Import immer zur Verfügung.
Weitere Einstellungen für Tutorials, Schritte, und Auslöser

Wenn du ein Tutorial unter "Abenteuerführer > Tutorials > Tutorial Editor > Name deines Tutorials" bearbeitest, gibt es die außer "Schritte" noch diverse andere Optionen für das gerade bearbeitet Tutorial. Die meisten sind selbsterklärend. Hier sind die anderen:
-	Neu starten: Startet einfach das Tutorial ab Schritt eins. Zum einfach Testen deines Tutorials.
-	Intro für Erstbenutzer abspielen: Spielt vor deinem Tutorial für den Spieler einen kurzen Text ab, in dem die Bedienung des Tutorials erklärt wird. Standardmäßig aus.
-	Anzeigen für: Legt Filterbedingungen für dein Tutorial fest. Diese sind Rasse, Klasse, und Skills. Dein Tutorial wir Spielern nur angezeigt, wenn sie die Bedingungen erfüllen. Wenn du beispielsweise "Mensch" und "Krieger" festlegst, weil dein Tutorial für Menschenkrieger ist, dann sehen es nur diese. Standardmäßig sind keine Bedingungen eingestellt.
-	Tastatur während Tutorialausgaben sperren: Immer, wenn das Tutorial einen Text abspielt, wie zum Beispiel den Starttext eines Schrittes, dann sperrt es sämliche Tasten für den Spieler. Er kann währen des Abspielens also nichts machen. Die Standardeinstellung ist "Ein".

Wenn du in einem Tutorial unter "Abenteuerführer > Tutorials > Tutorial Editor > Name deines Tutorials > Schritte > Schrittnummer und -name" die Schritte erstellst oder bearbeitest, gibt es diverse Optionen. Die Option "Laufende Ausgaben nicht abbrechen" ist standardmäßig auf "Ja" einstellt. Tutorialausgaben brechen als möglicherweise gerade laufende Audioausgaben nicht ab, sondern reihen sich in diese ein.

Und wenn du in einem Tutorial unter "Abenteuerführer > Tutorials > Tutorial Editor > Name deines Tutorials > Schritte > Schrittnummer und -name > Auslöser" die Auslöser erstellst gibt es die Einstellung "Alle erforderlich". Sie steht standardmäßig auf "Ja". Das bedeutet, dass bei mehreren Auslösern in diesem Schritt alle Auslöser wahr sein müssen, damit der Schritt als gelöst gilt.

## Infos zu einigen Auslöser-Elementen und -Werten
Die meisten Auslöser-Elemente sind selbsterklärend. Zu einigen musst du allerdings ein paar Details wissen:
-	Info Schritt: Dieser Auslöser hat keine Bedingung. Er dient für Schritte, bei denen du dem Spieler einfach nur etwas mitteilen möchtest, ohne auf irgendwelche Aktivitäten zu warten. Der Spieler kann bei diesem Schritt sofort zum nächsten Schritt wechseln.
-	Name Zieleinheit: Hier kannst du zwei Werte testen. "Texteingabe öffnen" gibt dir die Möglichkeit einen Namen oder Teil eines namens einzugeben. Zum Beispiel "Rüstungshändler". Mit "Id deines aktuellen Ziels" wird stattdessen gegen die eindeutige und sprachunabhängige NPC-ID deines aktuellen Ziels geprüft. Das hat den Vorteil, dass bei einer späteren Übersetzung niemand den von dir eingegebenen Namen oder Namensteil übersetzen muss.
-	TTS Zeichenfolge: Prüft alle TTS Ausgaben des Addons, ob der von dir eingegebene Text enthalten ist. Groß- und Kleinschreibung wird ignoriert.

## Ein paar Tipps zur Erstellung guter Tutorials
-	Versuche die Starttexte der Schritte mit deinen Erklärungen und Anweisungen für den Spieler kurz zu halten. Lange Texte kann sich niemand merken.
-	Versuche immer die gefordete Aktivität (z. B. "drücke STRG + SHIFT + TAB") immer an das Ende des Starttextes eines Schrittes zu stellen. Wenn du sie am Anfang eines längeren Textes stellst, hat der Spieler sie bereits vergessen, wenn der Text zu Ende ist.
-	Versuche sehr allgemeine Auslöser zu vermeiden, um Fehlauslösungen zu verhindern. Wenn du beispielsweise vom Spieler möchtest, dass dieser PFEIL RECHTS drückt, um auf den Menüpunkt "Annehmen" zu wechseln, dann verwenden als Auslöser nicht nur "Taste gedrückt: Pfeil rechts". Es gibt jede Menge Szenarien, bei denen der Spieler PFEIL RECHTS drücken kann, ohne auf "Annehmen" zu kommen. In dem Fall steckt er dann im Tutorial fest. Versuche immer möglichst eindeutige Auslöser zu verwenden. In unserem Beispiel wären das zwei Auslöser für den Schritt: 1. "Taste gedrückt: Pfeil rechts" und 2. "TTS Zeichenfolge: Annehmen".
-	Du kannst in deinen Schritt-Starttexten Platzhalter verwenden. Zurzeit stehen die folgenden Platzhalter zur Verfügung:
   - %name%: Wird durch den Namen des Spielers ersetzt
   - %class%: Wird durch die Klasse des Spielers ersetzt
   - %SKU_KEY_TUTORIALSTEPFORWARD%: Wird durch die Tastenkombination für Weiterschalten zum nächsten Schritt ersetzt
   - %SKU_KEY_TUTORIALSTEPREPEAT%: Wird durch die Tastenkombination für Wiederholen der Anweisungen des aktuellen Schrittes ersetzt
