# Auralith · Windows y Linux

**Recomendado: instala el launcher una vez y abre siempre Auralith desde él.**
Accede a Latest y descarga las nuevas versiones del juego sin tener que volver
a bajar y reemplazar archivos manualmente en cada release. En Windows mantén
activada la actualización automática; en Linux, el acceso del menú comprueba
y actualiza el juego antes de iniciarlo. Tus partidas se conservan.
Los instaladores siguientes incluyen el launcher; el ZIP del juego es una
alternativa para instalaciones manuales.

- [Instalador Windows x64](https://github.com/scanalesespinoza/auralith-releases/releases/download/launcher-stable/Auralith-Setup-1.1.0-Windows-x64.exe)
- [Instalador Linux x86_64](https://github.com/scanalesespinoza/auralith-releases/releases/download/launcher-stable/Auralith-Setup-1.1.0-Linux-x64.run)

Instala como usuario normal, sin administrador ni sudo. Crea accesos en tu
menú de aplicaciones; Windows permite además un acceso opcional en escritorio.
Ambos conservan el juego descargado, partidas e identidades al desinstalar.
El primer inicio descarga el juego si aún no está instalado.

En Linux, abre una terminal en la carpeta descargada:

```sh
chmod u+x Auralith-Setup-1.1.0-Linux-x64.run
./Auralith-Setup-1.1.0-Linux-x64.run
```

Linux usa un acceso de terminal que actualiza y abre el juego. Incluye el
runtime .NET 10, requiere Bash, Python 3.8+ y flock; se validó en Ubuntu 24.04.
Windows requiere .NET Framework 4.8 y conserva la interfaz gráfica del launcher.
[Guía de instalación y permisos](https://github.com/scanalesespinoza/auralith-releases/releases/download/launcher-stable/INSTALL.md).
[Checksums firmados](https://github.com/scanalesespinoza/auralith-releases/releases/download/launcher-stable/SHA256SUMS-INSTALLERS-1.1.0.txt).

[Descargar Launcher 1.1.0](https://github.com/scanalesespinoza/auralith-releases/releases/download/launcher-stable/Auralith-Launcher-1.1.0-Windows-x64.zip)

Extrae la carpeta y abre **AuralithLauncher.exe**. No hace falta una cuenta de
GitHub. Este ZIP ligero reconoce el juego instalado o lo descarga si falta.
Si usas 1.0.0, cierra ambos programas y reemplaza su EXE una sola vez. Desde
1.1.0 el propio launcher también puede actualizarse automáticamente.

El cliente busca el último release publicado, descarga los archivos modificados,
verifica su firma e integridad y activa la nueva versión. Permite reparar y
restaurar la versión anterior. Puedes jugar sin Internet una vez instalado.
Las partidas se conservan aparte y la actualización espera si el juego está abierto.
Jugar se bloquea durante las actualizaciones. El launcher tiene un icono propio
y conserva la versión anterior si una actualización del cliente falla al iniciar.

El juego es una demo en desarrollo. La Compañía permite aventuras cooperativas
de hasta cuatro jugadores por IP; Internet requiere una ruta accesible o VPN.

Este repositorio distribuye versiones e instrucciones. El desarrollo del juego
se mantiene separado. Los archivos sueltos EXE/PCK y manifiestos de los releases
son utilizados por el actualizador; para empezar utiliza el ZIP del cliente.

El cliente gráfico requiere Windows x64 y .NET Framework 4.8. Su ejecutable todavía no
posee certificado comercial de editor de Windows. Las actualizaciones del juego
sí se verifican mediante manifiesto RSA-SHA256 y hash de cada archivo.

No desactives las protecciones del sistema si una política impide ejecutarlo.
También puedes descargar el ZIP del juego desde
[la última versión del juego](https://github.com/scanalesespinoza/auralith-releases/releases/latest).
El canal `launcher-stable` es independiente y no sustituye Latest del juego.
