# Windows Alias Powershell

```bash
notepad $PROFILE
```

```bash
function get-gitstatus { git status }
function get-gitdiff { git diff --word-diff }
Set-Alias -Name gst -Value get-gitstatus
Set-Alias -Name gdw -Value get-gitdiff
```

```bash
. $PROFILE
```

### Updates 2023-11-25

Die `$PROFILE` Datei ergänzt um zwei Aliase:
```bash
Import-Module posh-git
Import-Module oh-my-posh

Set-PoshPrompt -Theme slimfat
# Set-PoshPrompt -Theme agnoster
# Set-PoshPrompt -Theme jandedobbeleer

function get-gitstatus { git status }
function get-gitworddiff { git diff --word-diff }

Set-Alias -Name gst -Value get-gitstatus
Set-Alias -Name gdw -Value get-gitworddiff
```