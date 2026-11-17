# Reference for Windows CLI commands to open Windows GUI tools

## Absolute path for `cmd`

```shell script
C:\Windows\System32\cmd.exe
```

## Open an elevated Command Prompt

Open CMD window and press `Ctrl + Shift + Enter`

## Process Manager

```shell script
taskmgr
```

## Performance monitor with tabular view 

```shell script
perfmon /res
```

## Updater

```shell script
wuauclt /updatenow
```

## System Configurator

```shell script
msconfig
```

## File Explorer

```shell script
explorer
```

## Calculator

```shell script
calc
```

## Control Panel tools

### Absolute path for `control`

```shell script
C:\Windows\System32\control.exe
```

### Disk Manager

```shell script
diskmgmt.msc
```

### Service Manager

```shell script
services.msc
```

### Device Manager

```shell script
devmgmt.msc
```

### Computer Manager

```shell script
compmgmt.msc
```

### Local Users and Groups

```shell script
lusrmgr.msc
```

### Group Policy 

```shell script
gpedit.msc
```

### Local security settings

```shell script
secpol.msc
```

### Task Scheduler

```shell script
taskschd.msc
```

### Shared Folders

```shell script
fsmgmt.msc
```

### Windows event viewer

```shell script
eventvwr.msc
```

## `Rundll32` commands

### Absolute path for `rundll32`

```shell script
C:\Windows\System32\rundll32.exe
```

### Power Options

```shell script
rundll32 Shell32.dll,Control_RunDLL powercfg.cpl
```

### Program Manager

```shell script
runDll32 shell32.dll,Control_RunDLL appwiz.cpl,,0
```

### Network Connections

```shell script
rundll32 shell32.dll,Control_RunDLL ncpa.cpl
```

### Network credentials editor

```shell script
rundll32 keymgr.dll, KRShowKeyMgr
```

### User environment variables editor

```shell script
rundll32 sysdm.cpl,EditEnvironmentVariables
```

### User Manager

```shell script
rundll32 shell32.dll,Control_RunDLL nusrmgr.cpl
```

## Windows 10+ URIs

### Call Windows Defender GUI

```shell script
start windowsdefender:
```
