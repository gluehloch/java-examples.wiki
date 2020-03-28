# ZSH aktualisieren

Das hier beschriebene Problem hat direkt nichts mit ZSH
zu tun. Im Zusammenhang mit ZSH, GIT und cygwin ist es
mir in letzter Zeit aber häufiger auf die Füsse gefallen.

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
