# DOS-Box Next Generation

Microsoft bietet ein neues Terminal an. Zur Zeit in der Betaphase:
[Windows Terminal Preview](https://www.microsoft.com/es-do/p/windows-terminal-preview/9n0dx20hk701?cid=storebadge&ocid=badge&rtc=1&WT.mc_id=-blog-scottha&activetab=pivot:overviewtab)


## Oh-My-Posh
Inspiriert von der oh-my-zsh gibt es eine Variante für die Powershell.
Die letzte Version war die 2.0.311
[oh-my-posh](https://www.powershellgallery.com/packages/oh-my-posh/2.0.311).
Es lohnt sich, nach einer aktuelleren Version zu schauen.

oh-my-post wird zusammen mit post-git installiert. Hier gibt es eine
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



Oh-my-posh
https://github.com/JanDeDobbeleer/oh-my-posh?WT.mc_id=-blog-scottha#themes

Nerd-Fonts
https://github.com/ryanoasis/nerd-fonts#option-3-install-script


Super Charging powershell
https://taraksharma.com/supercharging-powershell-with-hyper-oh-my-posh-posh-git/

* [Hyper.is](https://hyper.is/)
* [ConEmu](https://conemu.github.io/)
* Windows Terminal aus dem Windows App Store (Preview)