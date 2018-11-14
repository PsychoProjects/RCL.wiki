# global_settings
Die globalen Steuerungsparameter finden sich im Skript `global_settings`. Hier können alle Einstellungen des Experimentes vorgenommen werden

## Wo finde ich die global_settings?
Das global_settings-Skript befindet sich im oberen Teil der Projektstruktur. Wenn man das dort anklickt, wird rechts davon der Inhalt des Skripts angezeigt:
![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/global_settings.jpg)

Standardmäßg wird dort zunächst der Tab-Reiter `Run`angezeigt. Die Einstellungsparameter befinden sich aber im Tab-Reiter **`Prepare`**
![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/global_settings_prepare.jpg)

## Einstellungsmöglichkeiten
### Sprache der Dialoge
Hier kann eingestellt werden, in welcher Sprache die Dialoge angezeigt werden. Standardmäßig ist dies Deutsch:
<br>`var.dialog_language = Languages.DE`

Um auf Englisch umzustellen ändert man den Parameter `DE` auf `EN`:
<br>`var.dialog_language = Languages.EN`

### Anzeigedauer und Abstand der Stimuli
Da diese Parameter für das Experiment sehr entscheidend sind, sollten diese nur im äußersten Notfall angepasst werden, damit alle Probanten die selben Voraussetzungen haben.

Die Anzeigedauer der Stimuli wird im Millisekunden angegeben:
<br>`var.letter_dur = 33`

ebenso die Zeitspanne, die zwischen den Stimuli vergehen soll:
`var.isi = 66`

### Anzahl der Versuchdurchführungen
Ein Versuchdurchlauf besteht aus einem Durchlauf der Zeichen mit den zwei Ziffern. Eine Durchlaufschleife besteht aus 10 Versuchsdurchläufen. Über die Variable `numOfTrials` kann die Gesamtanzahl der Versuchsdurchläufe festgelegt werden. Dies gilt aktuell für den Test und das Training
<br>`var.numOfTrials = 90`

### SOA
SOA = stimulus onset asynchrony.
Hier wird festgelegt in welchem Abstand T2 auf T1 folgen soll. Das Experiment kennt nur zwei Abstände, nämlich einen Kurzen und einen langen:
<br>`var.shortSOA = 2`
<br>`var.longSOA = 6`

# Schrifteinstellungen der Stimuli
Hier werden Farbe und größe der angezeigten Stimuli festgelegt.
<br>`var.standardColor = 'white'`
<br>`var.salientColor = 'red'`
<br>`var.fontSize = 36`

