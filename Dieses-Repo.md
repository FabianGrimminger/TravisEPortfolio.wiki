# 1.Was ist das?
Dies ist ein Java Testprogramm, welches mit Maven gebaut wird. Es soll den Umgang mit Travis näher bringen.

# 2.Aufbau
Neben den Projektdateien liegen die .travis.yml und die pom.xml (für Maven) im Root-Verzeichnis
Im Src-Verzeichnis liegt im main-Package die Calculator Klasse, welche 4 einfache Rechenmethoden implementiert.
Im test-Package befindet sich für jede Methode ein kleiner Test.

#3.Verwendung
Ihr könnte das das Repository clonen und in euer eigenes Pushen. Wenn ihr Travis eingerichtet hab, seht ihr wie der Build und die Tests laufen. Wenn man einen Test absichtlich fehlschlagen lässt, sieht man wie Travis fehlschlägt und den Fehler meldet.