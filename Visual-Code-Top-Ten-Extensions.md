Hier meine Top-Ten der wichtigsten Extensions für Visual Code:

* JSON Quicktype: Erstellt aus einem JSON Objekt, je nach ausgewählter Zielsprache, eine entsprechende Klassenstruktur.
  Im Prinzip wird versucht die Vorteile der statischen Generierung, wie man sie von einer WSDL Beschreibung her kennt,
  in die dynamische Welt der JSON Objekte zu transportieren. Insbesondere wenn eine typisierte Sprache wie Typescript oder
  Java verwendet wird, offenbaren sich die Vorteile, da eine IDE helfend eingreifen kann, in dem sie Eigenschaften bzw. 
  Pfade zu Eigenschaften vorschlagen kann. Die Extension findet man hier:
  [JSON Quicktype](https://marketplace.visualstudio.com/items?itemName=quicktype.quicktype)
* Visual Code kommt von Haus aus mit einer guten GIT Unterstützung daher. Dennoch gibt
  es einige sehr interssante Extensions zu dem Thema:
  [Git History Diff](https://marketplace.visualstudio.com/items?itemName=huizhou.githd)
* Git Lens bietet Hover-Effekte an, um zu sehen, wer was in welcher Zeile geändert hat.
  [Git Lens Supercharged](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
* Der Rest-Client war im letzten Post ein Thema.
  [Rest-Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
* Indent Rainbow markiert farblichen Einrückungen. Interessant bei 'klammerlosen' Sprachen
  wie Python oder CSSS.
  [Indent Rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)
* TODO Highlight markiert TODO und FIXME Marker.
  [TODO Highlight](https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight)
* TODO Tree funktioniert ähnlich die TODO Highlight.
  [TODO Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)
* Auto Close Tag. Schliessen oder umbenennen von Tags.
  [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)



Bonus Runde:

 * Visual Code als GIT Editor einrichten. Vorher ist zu prüfen, ob `code --help` per Kommandozeile
   aufgerufen werden kann.
   ```
   git config --global core.editor "code --wait"
   ```

 * Visual Code als GIT Diff Tool einrichten:
   ```
   [diff]
       tool = default-difftool
   [difftool "default-difftool"]
       cmd = code --wait --diff $LOCAL $REMOTE
   ```
