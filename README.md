<p align="center">
  <img src="logo.png" alt="Logo de ToolboxRightNow" width="140">
</p>

<h1 align="center">ToolboxRightNow</h1>

<p align="center">
  <b>Tus carpetas, archivos, programas y sitios web, siempre al borde de la pantalla.</b>
</p>

ToolboxRightNow es una barra de acceso rápido para Windows. Permanece oculta en un borde de la pantalla y se despliega al acercar el cursor. Su cielo cambia según la hora, y tus enlaces pueden cambiar con cada momento del día.

## Características

- **Todo a un clic:** carpetas, archivos, programas y sitios web, con separadores, nombres e iconos a tu gusto.
- **Archivos recientes:** deja el cursor sobre una carpeta para ver sus diez elementos más recientes.
- **Arrastrar y soltar:** copia o mueve archivos a una carpeta de la barra, o ábrelos con un programa o script.
- **Menú del clic derecho:** abre en el explorador, cmd, VS Code o Claude, ejecuta como administrador y agrega tus propias opciones.
- **Atajo de teclado:** abre la barra con `Ctrl+Alt+B` y elige un enlace con las teclas `1` a `9`.
- **Cielo según la hora:** seis ambientes, del amanecer a la noche estrellada, con horarios fijos o según el sol de tu ciudad.
- **Momentos del día:** pausas activas, alimentación, familia y descanso, con avisos y enlaces propios para cada uno.
- **Copia de la barra:** exporta e importa tu configuración en un solo archivo.
- **A tu medida:** elige la pantalla, el borde y si se inicia con Windows.

## Instalación

1. Descarga `ToolboxRightNow.exe` desde [Releases](https://github.com/semilla-in/ToolboxRightNow/releases).
2. Guárdalo en una carpeta fija y ábrelo. No necesita instalador.

Requiere Windows con .NET Framework 4.5 o posterior. Se ha probado en Windows 11.

El programa no tiene firma digital, así que Windows puede mostrar una advertencia la primera vez que lo abras.

## Primeros pasos

1. Acerca el cursor a la pestaña del borde derecho de la pantalla.
2. Haz clic en el icono de la cabecera para abrir **Configuración**.
3. Agrega sitios web, archivos o carpetas con los botones superiores, o arrástralos a la barra.
4. Abre **Preferencias** con el engranaje para ajustar el resto.

| Para… | Haz esto |
|---|---|
| Cambiar un nombre | Clic en el nombre, en Configuración |
| Cambiar un icono | Clic en el icono, en Configuración |
| Ordenar los enlaces | Arrastra una fila sobre otra |
| Mover la barra | Arrastra su cabecera hacia arriba o abajo |
| Mover archivos en lugar de copiarlos | Mantén `Mayús` al soltarlos |
| Cerrar la aplicación | Clic derecho en el icono de la bandeja y luego **Salir** |

## Privacidad

Tus enlaces y preferencias se guardan solo en tu equipo, en `%LOCALAPPDATA%\ToolboxRightNow`. La aplicación se conecta a internet para consultar en GitHub si hay una versión más actual y para obtener los datos de los sitios web que agregas.

## Compilación

No hace falta Visual Studio. En PowerShell, desde la carpeta del proyecto:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

El resultado queda en `bin\ToolboxRightNow.exe`.

---
<p align="center">
  <a href="https://semilla.in">
    <img src="semilla_logo.png" height="32" alt="Semilla">
  </a>
<br>
  <sub>Una iniciativa en pro de la educación desde un enfoque humanista,<br>
  apoyada en la tecnología, el arte y el diseño.</sub>
<br>
  <a href="https://semilla.in"><b>semilla.in</b></a>
</p>
 
