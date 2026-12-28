# Brisa

The PC optimizer that doesn't lie. For Windows 10 and 11, 64-bit. Free, with no ads and no telemetry.

[**Download the latest version**](../../releases/latest)

Brisa cleans, checks and tunes your PC. You see what will change before it changes, and settings can be undone. Deleted files can't be recovered, so it shows you the list and asks first.

This repository only hosts the installer. The source code is not published here.

## Before you install

- The installer isn't digitally signed yet, so Windows may show "Windows protected your PC". Check the file first, as explained below. Then choose **More info** and **Run anyway**.
- Download Brisa only from the Releases page of this repository.

## Check the file

Each release lists the SHA-256 of its installer. In PowerShell, from the folder with the download:

```powershell
(Get-FileHash .\Brisa-Setup-1.1.0.exe -Algorithm SHA256).Hash
```

If the result doesn't match the one in the release, delete the file and don't open it.

---

# Brisa (español)

El optimizador de PC que no miente. Para Windows 10 y 11 de 64 bits. Gratis, sin anuncios y sin telemetría.

[**Descargar la última versión**](../../releases/latest)

Brisa limpia, revisa y ajusta tu PC. Ves qué va a cambiar antes de que cambie, y los ajustes se pueden deshacer. Los archivos borrados no se recuperan, por eso te enseña la lista y te pregunta antes.

Este repositorio solo guarda el instalador. El código fuente no se publica aquí.

## Antes de instalar

- El instalador aún no tiene firma digital, así que Windows puede mostrar «Windows protegió tu PC». Comprueba antes el archivo como se explica abajo. Después pulsa **Más información** y **Ejecutar de todas formas**.
- Descarga Brisa solo desde la página de versiones (Releases) de este repositorio.

## Comprobar el archivo

Cada versión indica el SHA-256 de su instalador. En PowerShell, desde la carpeta de la descarga:

```powershell
(Get-FileHash .\Brisa-Setup-1.1.0.exe -Algorithm SHA256).Hash
```

Si el resultado no coincide con el de la versión, borra el archivo y no lo abras.

Windows is a trademark of Microsoft. Brisa is an independent program.
