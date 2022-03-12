# Windows Alias Powershell

```
notepad $PROFILE
```

```
function get-gitstatus { git status }
function get-gitdiff { git diff --word-diff }
Set-Alias -Name gst -Value get-gitstatus
Set-Alias -Name gdw -Value get-gitdiff
```

```
. $PROFILE
```