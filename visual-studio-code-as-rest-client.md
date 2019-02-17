# Visual Studio Code als Rest Client verwenden

 1) Visual Studio Code installieren.
    (Visual Studio Code)[https://code.visualstudio.com/download]

 2) Die Erweiterung
    (Rest-Client)[https://marketplace.visualstudio.com/items?itemName=humao.rest-client] installieren.

 3) Einen bliebigen Workspace Folder anlegen und dort eine Datei
    anlegen, z.B. opendligadb.rest. Anhand der Dateiendung erkennt
    sich das Plugin für die Datei zuständig und bietet im Editor
    ein paar Utilities an z.B. 'Send Request'.

 4) Folgende Zeilen Code per Copy&Paste übernehmen und mit `Ctrl-Alt R`
    ausführen:
    ```
    POST http://www.openligadb.de/api/getmatchdata/bl1/2016/8 HTTP/1.1
    content-type: application/json
    ```
    Es geht auch einfacher. `https://example.com/comments/1` hinschreiben
    und wieder `Ctrl-Alt R` drücken. Nach den Ausführung des obigen
    Kommandos seht ihr die Fussballergebnisse von 20176 für den 8 Spieltag
    der Fussball Bundesliga.
 