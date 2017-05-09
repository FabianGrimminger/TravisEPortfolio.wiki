# Voraussetzung
Github Account

# 1.Travis mit Github verbinden
Bei [Travis](https://travis-ci.org) mit den Github Anmeldedaten anmelden und Authorisierung zustimmen

# 2. Repositories auswählen
In den Accountsettings kann eingestellt werden, für welche Repositories Travis arbeiten soll.

# 3. Repositories einstellen
In den Repository Settings können weitere spezifische Einstellungen vorgenommen werden.
Hier können auch benötigte Environment Variables gesetzten werden, welche nicht öffentlich sichtbar sein sollen.

# 4. .travis.yml zur Konfiguration schreiben
Der komplette Build und Testprozess wird definiert. Diese Datei liegt im Root-Verzeichnis
Alles was sich irgendwie Skripen lässt kann hier verwendet werden.
Travis selbst ist aber kein Build Tool, es wird meist Gradle, Maven oder Ant benötigt.
Alle Infos dafür befinden sich [hier](https://docs.travis-ci.com) 

# 5. Geschafft
Wenn alles richtig eingestellt wurde, wird Travis nun bei jedem Push auf Github oder Pull Request gestartet.

# Nochmal alles Wichtige zum Starten
[hier](https://docs.travis-ci.com/user/for-beginners)
