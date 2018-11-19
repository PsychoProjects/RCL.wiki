# Überblick
Das Anlegen einer neuen Sprache für die Dialoge ist generell recht einfach und besteht aus folgenden Schritten:
1. [Anlegen eines Sprachselektors](#anlegen-eines-sprachselektors)
2. [Hinzufügen einer neuen Sprachklasse](#hinzuf%C3%BCgen-einer-neuen-sprachklasse)
3. [Registrieren der neuen Sprache in der Klasse LanguageFactory](#erweitern-der-klasse-languagefactory)

Untenstehend wird im Detail erklärt, wie diese Schritte durchzuführen sind.

## Wo finde ich die Sprachklassen?
Die Sprachklassen finden sich im oberen Bereich des Projekts im Abschnitt `language_settings`
<br>![_Abb: Projekt_](https://github.com/PsychoProjects/RCL/blob/master/Documentation/language_settings.JPG)

# Anlage einer neuen Sprache
## Anlegen eines Sprachselektors 
Im Skript `language_support` befindet sich der Enum `Languages`
<br>![Abb: Enum Languages](https://github.com/PsychoProjects/RCL/blob/master/Documentation/class_languages.JPG)

Dieser Enum kann am Ende erweitert werden, wie hier z.B. um FR für die Sprache Französisch:
<br>![Abb: Enum Languages erweitern](https://github.com/PsychoProjects/RCL/blob/master/Documentation/class_languages_2.jpg)

## Hinzufügen einer neuen Sprachklasse
Am einfachsten kopiert man (unlinked!) eine bestehende Sprachklasse wie `language_german`:
<br>![Abb: Sprachklasse kopieren](https://github.com/PsychoProjects/RCL/blob/master/Documentation/class_language_copy.JPG)

und fügt sie direkt darunter wieder ein:
<br>![Abb: Sprachklasse einfügen](https://github.com/PsychoProjects/RCL/blob/master/Documentation/class_language_paste.JPG)

Das neue Skript benennt man dann um (Bsp: `language_french`)

Anschließend editiert man die darin enthaltene Klasse, indem man den Namen ändert und die Texte übersetzt
<br>![Abb: Sprachklasse editieren](https://github.com/PsychoProjects/RCL/blob/master/Documentation/language_class_edit.JPG)

## Erweitern der Klasse LanguageFactory 
Schließlich muss man die neue Sprache noch registrieren. Dies erfolgt in der Klasse `LanguageFactory` am Ende des Skripts `language_support`.

Damit die LanguageFactory die Sprache kennt, muss im Konstruktor (`__init__`) ein Aufruf der `__register()`-Methode eingefügt werden:
<br>![Abb: Registrieren](https://github.com/PsychoProjects/RCL/blob/master/Documentation/register_language.JPG)

# Einstellen der Sprache
Und abschließend muss man die Sprache noch im global_settings-Skript [einstellen](Einstellen-der-Sprache).