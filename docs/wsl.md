# WSL Basics

## Check if WSL is installed
```powershell
wsl --list --verbose
```

## Move a distro to another drive (D:)
```powershell
wsl --export <DistroName> D:\WSL\<DistroName>.tar
wsl --unregister <DistroName>
wsl --import <DistroName> D:\WSL\<DistroName> D:\WSL\<DistroName>.tar
wsl -d <DistroName>
```
