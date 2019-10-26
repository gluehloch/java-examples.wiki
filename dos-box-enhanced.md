# DOS-Box: Next Generation

Wer als Entwickler behauptet, er arbeitet unter Windows, der erntet
von seinen Linuc/MacOS Kollegen ein müdes lächeln. Die meisten IDEs sind 
mittlerweile unter Windows / Linux / MacOS erhältlich, sowie vom
Funktionsumfang und Haptik ähnlich. In einer Sache sind Linux 
und MacOS den Windows Besitzern immer noch weit überlegen:
Die Kommandozeile, Shell oder Termial kann unter Linux / MacOS
einfach mehr. Zwar kann der Windows Besitzer cygwin installieren,
eine perfekte Integration ist das leider nicht (immer). Man denke nur
an die unterschiedlichen Pfade: '/' statt '\'. Mit oder ohne `/cygwin`
Root. Das hat mittlerweile auch Microsoft erkannt und rüstet
an dieser Front seit einigen Jahren auf, um mehr Entwickler auf
die Windows Plattform zu ziehen. Eine der vielen Initiativen ist
die Powershell. Ich bin kein Spezialist, was Shell Skripte anbelangt,
aber so richtig anfreunden konnte ich mit der Powershell nie. Wenn
ich Skripte unter Windows schreibe, dann in der Regel für die 'bash'
Shell unter Verwendung von cygwin. Aber ich komme vom Thema ab.

Das neue Angebot an die Windows Entwickler heißt Windows-Terminal.
Die Applikation befindet sich in der Betaphase. Funktioniert allerdings
zuverlässig:
[Windows Terminal Preview](https://www.microsoft.com/es-do/p/windows-terminal-preview/9n0dx20hk701?cid=storebadge&ocid=badge&rtc=1&WT.mc_id=-blog-scottha&activetab=pivot:overviewtab).  

Die heißeste Killer-Shell unter Linux ist momentan `oh-my-zsh`. Auch
unter cygwin verfügbar. Nichts macht mehr auf einen Laien Eindruck,
als ein Coder/Hacker, der auf einer stylischen Shell arbeitet.
`oh-my-zsh` bietet neben den visuellen Eindrücken, interessante
Erweiterungen bei, die aus meiner Sicht, vor allem den Umgang mit GIT
betreffen. 


gibt es seit längerem die
[oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh) Shell. Im Zusammenspiel
mit git entsteht ein ziemlich cooles


## oh-my-posh | posh-git
Inspiriert von der oh-my-zsh Shell-Erweiterung, gibt es eine Variante
für die Powershell. [oh-my-posh](https://github.com/JanDeDobbeleer/oh-my-posh)
bzw. [oh-my-git](https://github.com/arialdomartini/oh-my-git).

Die letzte Version war die 2.0.311
[oh-my-posh](https://www.powershellgallery.com/packages/oh-my-posh/2.0.311).
Es lohnt sich, nach einer aktuelleren Version zu schauen.

[oh-my-posh](https://github.com/JanDeDobbeleer/oh-my-posh)
wird zusammen mit post-git installiert. Hier gibt es eine
dirkte Abhängigkeit. Das würde oh-my-posh bemängeln. Bevor die Installation
gestartet werden kann, müssen vermutlich die Sicherheitseinstellungen
der Powershell geändert werden. Dazu öffnet man als Administrator die
Powershell und setzt den folgenden Befehl ab:

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
Danach wechselt man wieder in die 'normale' Shell und kann die folgenden
Befehle ausführen:
```
Install-Module posh-git -Scope CurrentUser
Install-Module oh-my-posh -Scope CurrentUser
```

Im Anschluss kann das 'Theme' gesetzt werden
```
Set-Theme Agnoster
```
Das ist mein Favorit.

Und falls ihr in ein GIT Verzeichnis wechselt, wird euch auffallen,
dass einige GIT-Informationen farblich dargstellt werden. Falls
ihr nicht den passenden Zeichensatz habt, werden einige Zeichen
falsch dargestellt, so wie bei mir. Im Anschluss installiert man
sich den passenden Zeichensatz ergänzt um die sogenannten 'Powerline'
Symbole.

## Install Powerline Fonts#
Clone the powerline repository from GitHub.

git clone https://github.com/powerline/fonts.git
afterward, do the following:

cd fonts
.\install.ps1
Wait for all the fonts to be installed.

From this point onward, you can switch to Cmder and do the rest from there.

## Den Zeichensazt einstellen

"Noto Mono For Powerline
```
// To view the default settings, hold "alt" while clicking on the "Settings" button.
// For documentation on these settings, see: https://aka.ms/terminal-documentation

{
    "$schema": "https://aka.ms/terminal-profiles-schema",

    "defaultProfile": "{61c54bbd-c2c6-5271-96e7-009a87ff44bf}",

    "profiles":
    [
        {
            // Make changes here to the powershell.exe profile
            "guid": "{61c54bbd-c2c6-5271-96e7-009a87ff44bf}",
            "name": "Windows PowerShell",
            "commandline": "powershell.exe",
            "hidden": false,
            "fontFace": "Noto Mono For Powerline",
            "fontSize": 12
        },
        {
            // Make changes here to the cmd.exe profile
            "guid": "{0caa0dad-35be-5f56-a8ff-afceeeaa6101}",
            "name": "cmd",
            "commandline": "cmd.exe",
            "hidden": false
        },
        {
            "guid": "{b453ae62-4e3d-5e58-b989-0a998ec441b8}",
            "hidden": false,
            "name": "Azure Cloud Shell",
            "source": "Windows.Terminal.Azure"
        }
    ],

    // Add custom color schemes to this array
    "schemes": [],

    // Add any keybinding overrides to this array.
    // To unbind a default keybinding, set the command to "unbound"
    "keybindings": []
}
```

Oh-my-posh
https://github.com/JanDeDobbeleer/oh-my-posh?WT.mc_id=-blog-scottha#themes

Nerd-Fonts
https://github.com/ryanoasis/nerd-fonts#option-3-install-script


Super Charging powershell
https://taraksharma.com/supercharging-powershell-with-hyper-oh-my-posh-posh-git/

* [Hyper.is](https://hyper.is/)
* [ConEmu](https://conemu.github.io/)
* Windows Terminal aus dem Windows App Store (Preview)