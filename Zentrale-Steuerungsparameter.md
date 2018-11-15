# global_settings
Die globalen Steuerungsparameter finden sich im Skript `global_settings`. Hier können alle Einstellungen des Experimentes vorgenommen werden.

## Wo finde ich die global_settings?
Das global_settings-Skript befindet sich im oberen Teil der Projektstruktur. Wenn man das dort anklickt, wird rechts davon der Inhalt des Skripts angezeigt:
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/global_settings.jpg)

Standardmäßg wird dort zunächst der Tab-Reiter `Run`angezeigt. Die Einstellungsparameter befinden sich aber im Tab-Reiter **`Prepare`**
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/global_settings_prepare.jpg)

## Einstellungsmöglichkeiten
### Sprache der Dialoge
Hier kann eingestellt werden, in welcher Sprache die Dialoge angezeigt werden. Standardmäßig ist dies Deutsch:
* `var.dialog_language = Languages.DE`

Um auf Englisch umzustellen ändert man den Parameter `DE` auf `EN`:
* `var.dialog_language = Languages.EN`

### Anzeigedauer und Abstand der Stimuli
Da diese Parameter für das Experiment sehr entscheidend sind, sollten diese nur im äußersten Notfall angepasst werden, damit alle Probanten dieselben Voraussetzungen haben.

Die Anzeigedauer der Stimuli wird im Millisekunden angegeben:
* `var.letter_dur = 33`

ebenso die Zeitspanne, die zwischen den Stimuli vergehen soll:
* `var.isi = 66`

### Anzahl der Versuchsdurchführungen
Ein Versuchsdurchlauf besteht aus einem Durchlauf der Zeichen mit den zwei Ziffern. Eine Runde besteht aus 10 Versuchsdurchläufen. Vor jeder Runde wird dem Probanden angezeigt, in welcher Runde er sich gerade befindet und wie viele Runden noch vor ihm liegen.

Über die Variable `num_of_laps` kann die Anzahl der Runden festgelegt werden. Dies gilt aktuell für den Test und das Training
* `var.num_of_laps = 9` ergibt 9 Runden mit 10 Durchläufen

### SOA
SOA = stimulus onset asynchrony.
Hier wird festgelegt in welchem Abstand T2 auf T1 folgen soll. Das Experiment kennt nur zwei Abstände, nämlich einen Kurzen und einen langen:
* `var.shortSOA = 2`
* `var.longSOA = 6`

# Schrifteinstellungen der Stimuli
Hier werden Farbe und Größe der angezeigten Stimuli festgelegt.
* Farbe der Stimuli
   * `var.standardColor = 'white'`
* Farbe des hervorgehobenen Stimulus
   * `var.salientColor = 'red'`
* Größe der Stimuli
   * `var.fontSize = 36`

