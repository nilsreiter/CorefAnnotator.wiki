Inhaltsverzeichnis:

* [Herausfinden, ob Java installiert ist](#herausfinden-ob-java-installiert-ist)
* [Java installieren](#java-installieren)


## Herausfinden, ob Java installiert ist

*Bitte das Betriebssystem beachten!*

### Mac OS

Das Programm "Terminal" in /Applications/Utilities starten,  `java -version` eingeben und Enter drücken. Wenn Java *nicht* installiert ist, erscheint `-bash: java: command not found` im Fenster. Wer Java installiert hat, sieht etwas so ähnlich wie das hier:
```
openjdk version "13" 2019-09-17
OpenJDK Runtime Environment (build 13+33)
OpenJDK 64-Bit Server VM (build 13+33, mixed mode, sharing)
```
![Terminal-Fenster mit Java-Installation](img/terminal-with-java.png)


### Windows

Wenn Java installiert ist, sollte es im Programmmenü eine gleichnamige Gruppe mit Anwendungen wie z.B. "Info zu Java" geben, wie im Screenshot gezeigt.

![Startmenu mit Java-Verzeichnis](img/win-startmenu.png)

## Java installieren

Die einfachste Variante, um Java zu installieren, ist, ein Installationspaket von [AdoptOpenJDK](https://adoptopenjdk.net) herunterzuladen. Auszuwählen ist die Java-Version (8, 11, oder 13) sowie die JVM ("java virtual machine"). Wenn nichts besonderes dagegenspricht, sollte die neueste Version (derzeit: 13) sowie die HotSpot VM verwendet werden. 

Je nach Betriebssystem dann das Installationspaket herunterladen, ausführen und den Anweisungen auf dem Bildschirm folgen.