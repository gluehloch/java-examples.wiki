# ZSH aktualisieren

Das hier beschriebene Problem hat direkt nichts mit ZSH
zu tun. Im Zusammenspiel von ZSH, GIT und cygwin ist es
mir in letzter Zeit aber häufiger auf die Füße gefallen.

Hntergrund: ZSH ist vor allem eine Sammlung von Aliasen
und hilfreichen Bash-Shell Skripten. Diese werden bei
mir unter cygwin ausgeführt. Cygwin und Linux an sich
erwartet ein einfaches `LF` (LineFeed), während
DOS/Windows auf `CRLF` (Carriage Return und LineFeed) setzt.
Das ist vor allem dann problematisch, da der Shell-Interpreter
`CRLF` nicht mag.

Vor cygwin 1.7.9 war es möglich, cygwin so zu konfigurieren,
dass `CRLF` Dateien verarbeiten werden können. Diese Option
gibt es in den aktuellen Versionen nicht mehr.

Im Verzeichnis finden sich zwei Dateien:
test.sh und test-crlf.sh.
Die eine Datei ohne `CRLF` kann man ausführen. Die andere
beendet sich mir einer Fehlermeldung.

Das GIT Repository auf meinem Rechner hat die folgende
Konfiguration:
```
autocrlf = true
```

TODO: Default sollte der auf FALSE stehen. Dabei die
globale Konfiguration nicht vergessen.

Allerdings gibt es unter Windows noch zwei weitere GIT
Konfigurationen, die Einfluß nehmen können:
```
$ git config --global --edit
$ git config --system --edit
$ git config --local --edit

$ git config --global -l
```
Letzters funktioniert nur in einem lokalen GIT Repository.


Bei der Einrichtung von ZSH unter cygwin habe ich mir ein
'Line-Feed' Problem eingefangen. Mein GIT Client konvertiert
bei jeder Aktualisierung die 'Line-Feeds' von Unix auf Windows.

Meine Einstellungen
  * Windows Desktop: `autocrlf = false` und `eol = lf`
  * TODO: Ist das vielleich das Problem? Allerdings
    lassen sich dann die Skripte nicht mehr ausfuehren,
    wenn ich GIT die Konvertierung durchfuehren lasse.

Falls das 'Line-Feed' nicht passt, erhalte ich eine ganze
Latte an Merge-Konflikten. Das ist ärgerlich, weil ich selbst
keine Änderungen vorgenommen habe. Man kann aber GIT sagen,
dass er alle Änderungen aus dem Remote-Repository übernehmen
soll:

`git pull -s recursive -X theirs <remoterepo or other repo>`

oder

`git pull -X theirs`

Oder falls die Dateien bereits in einem konfliktbehaftetem 
Zustand sind:

`git checkout --theirs path/to/file`

Im letzteren Fall wäre eine Möglichkeit wünschenswert, alle 
betreffenden Dateien anzusprechen, statt nur speziell einzelne
Dateien.
  
##
* Entfernen alle `\r` aus einer Textdatei:
  ```
  sed -i 's/\r$//' script
  ```

### Links
* [Cygwin 1.7.9 and DOS Line Endings](https://community.perforce.com/s/article/2973)