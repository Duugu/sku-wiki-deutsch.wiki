# Inhaltsverzeichnis
- [NVDA Sapi installieren](https://github.com/Duugu/sku-wiki-deutsch/wiki/How-To-Anderes#installation-von-nvda-sapi)
- [Wie man eine Aura erstellt](https://github.com/Duugu/sku-wiki-deutsch/wiki/How-To-Anderes#so-erstellst-du-eine-aura)
- [Automatisches Wirken von Begleiterzaubern ein-/ausschalten](https://github.com/Duugu/sku-wiki-deutsch/wiki/How-To-Anderes#so-schaltest-du-das-automatische-wirken-von-begleiterzaubern-einaus)
- [Letzter Ausweg, wenn dein Charakter feststeckt](https://github.com/Duugu/sku-wiki-deutsch/wiki/How-To-Anderes#letzter-ausweg-wenn-dein-charakter-feststeckt)
- [Wie man Berufe verlernen kann](https://github.com/Duugu/sku-wiki-deutsch/wiki/How-To-Anderes#wie-man-berufe-verlernt)


# Installation von NVDA Sapi
Lade zunächst die erforderliche Datei herunter: https://tiflojuegos.com/download/get/1697/nvda-sapi
Entpacke NVDA sapi und stelle sicher, dass der Ordner nur NVDA sapi heißt, dann verschiebe ihn auf dein Laufwerk C:.
Nachdem du den Ordner auf dein C-Laufwerk verschoben hast, öffnest du die 32- und 64-Bit-Reg-Dateien und wählst "Ja" für beide Dateien.
Gehe im Sku-Menü im Spiel (Shift + f1) zu Chat > Optionen > TTS-Pausen-Tags und setze sie auf Aus.
Wähle dann NVDA sapi als deine Sapi-Stimme (Chat > Optionen > TTS-Stimme) und schon kann es losgehen!

# So erstellst du eine Aura
Unter "Auren > Neu" kannst du so viele "Auren" erstellen, wie du möchtest. Auren sind individuelle Überwachungseinheiten, die unter bestimmten Bedingungen aktiviert werden.
Jede Aura hat eine oder mehrere Bedingungen und Aktionen. Wenn alle Bedingungen einer Aura erfüllt sind, werden die Aktionen der Aura ausgeführt. Bedingungen können Dinge wie "Zaubername", "Gegenstandsname", "Ziel" usw. sein. Aktionen können entweder im Chat oder per Audio ausgegeben werden.

Eine Aura erstellen:
WICHTIG: In diesem Menü haben die ENTER- und RECHTS/LINKS-Pfeiltasten eine andere Bedeutung. Gehe immer mit dem rechten Pfeil nach rechts, nicht mit ENTER. ENTER schließt die Erstellung ab.

- Gehe zu Auren > Neue Aura und gehe rechts auf Wenn
- Lege mindestens eine Bedingung für die Aura fest. Jede Bedingung besteht immer aus drei Elementen:
	- Attribut: die Eigenschaft, auf die sich die Bedingung bezieht. Beispiele: Zaubername, Auratyp (Buff oder Debuff), Ereignistyp.
	- Operator: Der Operator, der verwendet wird, um den aktuellen Wert des Attributs mit dem von dir festgelegten Wert zu vergleichen. Beispiele: "gleich", "ungleich", "größer als", "kleiner als".
	- Wert: Der Wert, der mit Hilfe des Operators gegen den aktuellen Wert des Attributs bewertet wird.
- Beispiel: "Attribut" ist "Zaubername", "Operator" ist "Gleich" und "Wert" ist "Arkane Intelligenz". Die endgültige Bedingung wäre "Wenn der Name des Zaubers gleich Arkane Intelligenz ist".

Wenn du also rechts von Neue Aura > Wenn gehst, befindest du dich in der Liste der Attribute und musst ein Attribut für die erste Bedingung auswählen. Dann gehst du nach rechts und wählst einen Operator aus. Dann gehst du nach rechts und wählst einen Wert aus. Damit ist die erste Bedingung festgelegt. Wenn du dann wieder nach rechts gehst, erscheint wieder die Attributliste und du kannst eine zweite Bedingung (mit Attribut, Operator und Wert) für die Aura festlegen.

Wenn du keine zusätzlichen Bedingungen festlegen willst, musst du die Aktion festlegen, die ausgeführt wird, wenn alle Bedingungen wahr sind. Dazu wählst du das Attribut "Aktion" in der Attributliste aus und gehst wieder nach rechts. Dort findest du eine Liste mit allen verfügbaren Aktionen (Audioausgabe, Chatausgabe, etc.). Wähle eine Aktion aus der Liste aus und gehe wieder nach rechts. Dort findest du alle Werte, die du der Ausgabe hinzufügen kannst. Beispiele: "Zaubername", "Ziel", usw. Wenn du wieder nach rechts gehst, werden wieder alle Attributwerte aufgelistet und du kannst einen anderen Attributwert für die Ausgabe auswählen. Wenn du mindestens eine Bedingung (Attribut, Operator, Wert) und eine Aktion ausgewählt hast, kannst du die Erstellung der neuen Aura mit ENTER abschließen.

# So schaltest du das automatische Wirken von Begleiterzaubern ein/aus
/petautocastoff zaubername<br>
/petautocaston zaubername<br>
/petautocasttoggle zaubername<br>

# Letzter Ausweg, wenn dein Charakter feststeckt
Wenn dein Charakter völlig feststeckt oder du nicht zu deiner Leiche und einem Geistheiler zurückkehren kannst, kannst du den Blizzard-Service für feststeckende Charaktere nutzen, um deinen Charakter an einen sicheren Ort zu bringen. 
- Logge dich mit diesem Charakter aus.
- Gehe zu https://eu.battle.net/support/en/help/wf/wow/586/834
- Logge dich mit deinem battle.net-Account ein, falls du noch nicht eingeloggt bist.
- Wähle unten auf der Seite Weiter.
- Finde den Charakter in der Liste und klicke auf Charakter auswählen.
- Klicke auf Charakter verschieben.
Es gibt eine unbekannte Grenze dafür, wie schnell du diesen Service nutzen kannst. Wahrscheinlich kannst du ihn nicht jede Minute nutzen.<br>
Und die Seite ist langsam. Warte einfach, bis sie geladen ist.

# Wie man Berufe verlernt
Achtung! Wenn du die folgenden Skripte verwendest, werden die Fertigkeiten ohne weitere Prüfung verlernt. Sei sehr vorsichtig, damit du nicht die falsche Fertigkeit verlernst!

Verwende zunächst das folgende Skript, um alle verfügbaren Fertigkeiten mit ihren IDs aufzulisten:
/script for x=1,GetNumSkillLines() do local n=GetSkillLineInfo(x) print(x,n) end

Die Fähigkeiten und IDs werden im Chat ausgedruckt. Finde den Beruf, den du verlernen möchtest, und seine ID. Zum Beispiel "7 Lederverarbeitung", wobei 7 die ID ist. Verwende dann das folgende Skript mit dieser ID, um diesen Beruf ohne zusätzliche Prüfung zu verlernen:
/script AbandonSkill(id)

Ersetze id durch die tatsächliche ID des Berufs, den du verlernen möchtest.
Wenn alles geklappt hat, sollte im Chat eine Meldung wie "Du hast xy verlernen" erscheinen.
Bitte beachte, dass bei allen Skripten zwischen Groß- und Kleinschreibung unterschieden wird.