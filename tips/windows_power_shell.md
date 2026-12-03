# PowerShell tips

### Set new default path for newly opened Windows Terminal instances with PS
```
notepad $PROFILE
>>> Set-Location "D:\Path\To\New\Base\Directory"
```

### Clear all commands history (*be careful!)
```PowerShell
Clear-History
Remove-Item (Get-PSReadLineOption).HistorySavePath -ErrorAction SilentlyContinue
```

### Set aliases for commands in PS
```PowerShell
# on PathNotFound we can create file with aliases like this:
# > New-Item -Path "$PROFILE" -ItemType "File" -Force

notepad $PROFILE
>>> function tf { task --taskfile Taskfile-local.yml @args }
>>> ...
# save & restart PS

# now we can run any task commands from our custom local config doing like this:
> tf -- manage_py -- runserver
> tf -- test -- app_name.module_name.tests.tests_models
```

### Set all vars from `.env` file
```PowerShell
Get-Content .env | foreach {
  $name, $value = $_.split('=')
  if ([string]::IsNullOrWhiteSpace($name) -or $name.Contains('#')) {
    return
  }
  Set-Content env:\$name $value
}
```

### First install PowerShell Installer script (like `pyenv-win`)
```PowerShell
> Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
    + CategoryInfo          : SecurityError: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess
...
> # fix - set execution policy
> Get-ExecutionPolicy
    Restricted
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
    [y]
> Get-ExecutionPolicy
    RemoteSigned
> # now we can install `pyenv-win` :)
```


### Count time running application (like `time` in NIX)
```PowerShell
Measure-Command { python script.py }
```
