# Visual Studio Code als Rest Client verwenden

 1) Visual Studio Code installieren.
    [Visual Studio Code](https://code.visualstudio.com/download)
 2) Die Erweiterung
    [Rest-Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) installieren.
 3) Einen bliebigen Workspace Folder anlegen und dort eine Datei
    anlegen, z.B. opendligadb.rest. Anhand der Dateiendung erkennt
    das Plugin, dass es für diese Datei zuständig ist und bietet im
    Editor ein paar Utilities an, z.B. das 'Send Request'. Neben
    der Endung `.rest` wird auch `.http` von der Extension akzeptiert.
 4) Folgende Zeilen Code per Copy&Paste übernehmen und mit `Ctrl-Alt R`
    ausführen:
    ```bash
    POST http://www.openligadb.de/api/getmatchdata/bl1/2016/8 HTTP/1.1
    Accept: content-type: application/json
    ```
    oder falls eine Response im XML Format gewünscht ist (Fachbegriff Content Negotiation):
    ```bash
    POST http://www.openligadb.de/api/getmatchdata/bl1/2016/8 HTTP/1.1
    Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
    ```
 5) Es geht ein Stück weit einfacher.
    `https://example.com/comments/1` hinschreiben
    und `Ctrl-Alt R` eingeben. Nach der Ausführung des obigen
    Kommandos seht ihr die Fussballergebnisse von 2016 für den 8 Spieltag
    der Fussball Bundesliga.
 6) Mit `#` wird eine Kommentarzeile eingeleitet und kann als Trennersymbol
    zwischen den verschiedenen Requests dienen.
    ```bash
    ### Request JSON response

    POST http://www.openligadb.de/api/getmatchdata/bl1/2016/8 HTTP/1.1
    Accept: content-type: application/json

    #### Request XML Response

    POST http://www.openligadb.de/api/getmatchdata/bl1/2016/8 HTTP/1.1
    Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
    Accept-Language: de,en-US;q=0.7,en;q=0.3
    Accept-Encoding: gzip, deflate, br
    ```

 