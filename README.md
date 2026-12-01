# Auralith · versiones para Windows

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

El cliente requiere Windows x64 y .NET Framework 4.8. Su ejecutable todavía no
posee certificado comercial de editor de Windows. Las actualizaciones del juego
sí se verifican mediante manifiesto RSA-SHA256 y hash de cada archivo.

No desactives las protecciones del sistema si una política impide ejecutarlo.
También puedes descargar el ZIP del juego desde
[la última versión del juego](https://github.com/scanalesespinoza/auralith-releases/releases/latest).
El canal `launcher-stable` es independiente y no sustituye Latest del juego.
