# Ka downloads

Installers for [Ka](https://ka-app.github.io), a private second brain that runs entirely on your computer.

This repository holds **no source code**, only the installers attached to [Releases](https://github.com/ka-app/downloads/releases).

- **Download page:** https://ka-app.github.io/download.html (SHA-256 checksums and VirusTotal reports for every file)
- **First launch help** (the beta isn't code-signed yet): https://ka-app.github.io/first-launch.html

Check a file before opening it:

```
# Windows (PowerShell)
Get-FileHash .\Ka_x.y.z_x64-setup.exe -Algorithm SHA256
# Mac
shasum -a 256 ~/Downloads/Ka_x.y.z_aarch64.dmg
```

Each release also lists every checksum in `SHA256SUMS.txt`.
