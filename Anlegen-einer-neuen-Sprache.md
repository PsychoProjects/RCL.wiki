# Überblick
Das Anlegen einer neuen Sprache für die Dialoge ist generell recht einfach und besteht aus folgenden Schritten:
1. [Anlegen eines Sprachselektors](Anlegen-einer-neuen-Sprache#anlegen-eines-sprachselektors)
2. [Hinzufügen einer neuen Sprachklasse](Anlegen-einer-neuen-Sprache/_edit#hinzuf%C3%BCgen-einer-neuen-sprachklasse)
3. [Erweitern der Klasse LanguageFactory](Anlegen-einer-neuen-Sprache/_edit#erweitern-der-klasse-languagefactory)

Untenstehend wird im Detail erklärt, wie diese Schritte durchzuführen sind.

## Wo finde ich die Sprachklassen?
Die Sprachklassen finden sich im oberen Bereich des Projekts im Abschnitt `language_settings`
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/language_settings.JPG)

# Anlage einer neuen Sprache
## Anlegen eines Sprachselektors 
Im Skript `language_support` befindet sich der Enum `Languages`
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/class_languages.JPG)

Dieser Enum kann am Ende erweitert werden, wie hier z.B. um FR für die Sprache Französisch:
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/class_languages_2.jpg)

## Hinzufügen einer neuen Sprachklasse
Am einfachsten kopiert man eine bestehende Sprachklasse wie `language_german`:
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/class_language_copy.JPG)

und fügt sie direkt darunter wieder ein:
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/class_language_paste.JPG)

Das neue Skript benennt man dann um (Bsp: `language_french`)

Anschließend editiert man die darin enthaltene Klasse, indem man den Namen ändert und die Texte übersetzt
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/language_class_edit.JPG)

## Erweitern der Klasse LanguageFactory 
Schließlich muss man noch dafür sorgen, dass die Sprache auch genutzt werden kann. Die Instanz der jeweiligen Sprach-Klasse wird in der `LanguageFactory` in der Methode `getLanguage` erzeugt. Die Klasse findet sich im Skript `language_support`.

Dort muss das If-Statement um die neue Sprache erweitert werden:
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/language_factory_extend.JPG)

# Einstellen der Sprache
Und abschließend muss man die Sprache noch im global_settings-Skript [einstellen](https://github.com/AchimImKaff/RCL/wiki/Einstellen-der-Sprache).