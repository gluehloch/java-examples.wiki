## Visual Code Top Ten Extension

Hier meine Top-Ten der wichtigsten Extensions für Visual Code:

1) JSON Quicktype: Erstellt aus einem JSON Objekt, je nach ausgewählter Zielsprache,
   eine entsprechende Klassenstruktur.
   Im Prinzip wird versucht die Vorteile der statischen Generierung, wie man sie von einer WSDL  Beschreibung her kennt,
   in die dynamische Welt der JSON Objekte zu transportieren. Insbesondere wenn eine typisierte Sprache wie Typescript oder
   Java verwendet wird, offenbaren sich die Vorteile, da eine IDE helfend eingreifen kann, in dem sie Eigenschaften bzw. 
   Pfade zu Eigenschaften vorschlagen kann. Die Extension findet man hier:
  [JSON Quicktype](https://marketplace.visualstudio.com/items?itemName=quicktype.quicktype)
2) Visual Code kommt von Haus aus mit einer guten GIT Unterstützung daher. Dennoch gibt
   es einige sehr interssante Extensions zu dem Thema:
   [Git History Diff](https://marketplace.visualstudio.com/items?itemName=huizhou.githd)
3) Git Lens bietet Hover-Effekte an, um zu sehen, wer was in welcher Zeile geändert hat.
   [Git Lens Supercharged](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
4) Der Rest-Client war im letzten Post ein Thema.
   [Rest-Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
5) Indent Rainbow markiert farblichen Einrückungen. Interessant bei 'klammerlosen' Sprachen
   wie Python oder CSSS.
   [Indent Rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)
6) TODO Highlight markiert TODO und FIXME Marker.
   [TODO Highlight](https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight)
7) TODO Tree funktioniert ähnlich die TODO Highlight.
   [TODO Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)
8) Auto Close Tag. Schliessen oder umbenennen von Tags.
   [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
9) Jetzt wird es schwierig. Vielleicht ist es eine gute Idee, Visual Code mit Extensions nicht zu
   überfrachten. Ob es eine kritische Anzahl von installierten Extensions gibt?
10) Ab diesem Punkt schreibe ich selber meine Extensions. Möglicherweise bekomme ich dann ein
    Gefühl, wie sich Extensions im allgemeinen auf die IDE auswirken:
    [Visual Code: Your First Extension](https://code.visualstudio.com/api/get-started/your-first-extension)

## Bonus Runde:

 * Visual Code als GIT Editor einrichten. Vorher ist zu prüfen, ob `code --help` per Kommandozeile
   aufgerufen werden kann.
   ```bash
   git config --global core.editor "code --wait"
   ```

 * Visual Code als GIT Diff Tool einrichten:
   ```
   [diff]
       tool = default-difftool
   [difftool "default-difftool"]
       cmd = code --wait --diff $LOCAL $REMOTE
   ```
