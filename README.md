<p align="center">
  <img src="docs/logo.png" alt="Logo de ToolboxRightNow" width="128">
</p>

<h1 align="center">ToolboxRightNow</h1>

<p align="center">
  <b>Tus carpetas, programas y sitios web, siempre al borde de la pantalla.</b>
</p>

<p align="center">
  <a href="https://github.com/semilla-in/ToolboxRightNow/releases/latest"><b>Versión 1.2</b></a> · 29 de diciembre de 2026
</p>

<p align="center">
  <a href="https://github.com/topics/desktop"><code>desktop</code></a>
  <a href="https://github.com/topics/launcher"><code>launcher</code></a>
  <a href="https://github.com/topics/productivity"><code>productivity</code></a>
  <a href="https://github.com/topics/windows"><code>windows</code></a>
</p>

ToolboxRightNow es una barra de acceso rápido para Windows. Permanece oculta en un borde de la pantalla y se despliega al acercar el cursor. Su cielo cambia según la hora, y tus enlaces pueden cambiar con cada momento del día.

<p align="center">
  <img src="docs/claro.png" alt="La barra en el borde derecho de la pantalla y, a su lado, el panel de Configuración con la lista de enlaces, en el tema claro" width="800">
</p>

## Descarga

<p align="center">
  <a href="https://github.com/semilla-in/ToolboxRightNow/releases/latest/download/ToolboxRightNow.exe"><img src="docs/descargar_windows.png" alt="Descargar ToolboxRightNow para Windows" width="320"></a>
</p>

<p align="center">
  <a href="NOVEDADES.md"><img src="docs/enlace_novedades.png" alt="Novedades de cada versión" width="320"></a>
  <a href="https://github.com/semilla-in/ToolboxRightNow/releases"><img src="docs/enlace_versiones.png" alt="Versiones anteriores" width="320"></a>
</p>

## Características

- **Todo a un clic:** carpetas, archivos, programas y sitios web, con separadores, nombres e iconos a tu gusto.
- **Espacios de trabajo:** un clic abre todo lo de un proyecto, en el orden que elijas. Cada carpeta puede abrirse en el explorador, en la terminal o en VS Code.
- **Archivos recientes:** deja el cursor sobre una carpeta para ver sus diez elementos más recientes.
- **Arrastrar y soltar:** copia o mueve archivos a una carpeta de la barra, o ábrelos con un programa o script.
- **Menú del clic derecho:** abre en el explorador, cmd, VS Code o Claude, y ejecuta como administrador o con parámetros. También puedes agregar tus propias opciones.
- **Atajo de teclado:** abre la barra con `Ctrl+Alt+B` y elige un enlace con las teclas `1` a `9`.
- **Acciones en serie:** activa las marcas de ejecutado para seguir una rutina paso a paso y reiníciala cuando quieras.
- **Cielo según la hora:** seis ambientes, del amanecer a la noche estrellada, con horarios fijos o según el sol de tu ciudad.
- **Momentos del día:** pausas activas, alimentación, familia y descanso, con avisos y enlaces propios para cada uno.
- **Copia de la barra:** exporta e importa tu configuración en un solo archivo.
- **A tu medida:** elige la pantalla, el borde y si se inicia con Windows. Los colores siguen el tema claro u oscuro de tu equipo.
- **Aviso de versión nueva:** te indica cuándo hay una versión más actual, sin descargar ni instalar nada por su cuenta.

<p align="center">
  <img src="docs/oscuro.png" alt="La barra y el panel de Configuración de noche, en el tema oscuro, con la página Momentos del día" width="800">
</p>

## Instalación

1. [Descarga `ToolboxRightNow.exe`](#descarga).
2. Guárdalo en una carpeta fija.
3. Ábrelo. No necesita instalador.

Para actualizar, cierra la aplicación, reemplaza el archivo por el nuevo y ábrelo. Tus enlaces y preferencias se conservan.

Requiere Windows con .NET Framework 4.5 o posterior. Se ha probado en Windows 11.

El programa no tiene firma digital, así que Windows puede mostrar una advertencia la primera vez que lo abras.

## Primeros pasos

<img align="right" src="docs/espacio.png" alt="Lista de un espacio de trabajo con una carpeta, un documento, un programa, un sitio web y la opción Abrir todo" width="260">

1. Acerca el cursor a la pestaña del borde derecho de la pantalla.
2. Haz clic en el icono de la cabecera para abrir **Configuración**.
3. Agrega sitios web, archivos o carpetas con los botones superiores, o arrástralos a la barra.
4. Ajusta el resto en las páginas de la izquierda.

<br clear="right">

| Para… | Haz esto |
|---|---|
| Cambiar un nombre o un icono | Haz clic en él, en **Configuración** |
| Ordenar los enlaces | Arrastra una fila sobre otra, en **Configuración** |
| Mover la barra | Arrastra su cabecera hacia arriba o abajo |
| Mover archivos en lugar de copiarlos | Mantén `Mayús` al soltarlos |
| Crear un espacio de trabajo | Abre **Espacios de trabajo** y pulsa **Nuevo espacio de trabajo** |
| Abrir solo una parte de un espacio | Deja el cursor sobre él y elige un elemento de la lista |
| Eliminar un elemento | Haz clic derecho sobre él y elige **Eliminar de la barra** |
| Marcar lo que ejecutas | Activa **Marcar los ítems al ejecutarlos**, en **General** |
| Reiniciar una serie | Haz clic en la flecha circular al final de la barra |
| Cerrar la aplicación | Haz clic derecho en el icono de la bandeja y elige **Salir** |

## Privacidad

Tus enlaces y preferencias se guardan solo en tu equipo, en `%LOCALAPPDATA%\ToolboxRightNow`. La aplicación se conecta a internet para consultar en GitHub si hay una versión más actual y para obtener los datos de los sitios web que agregas.

## Preguntas frecuentes

<details>
<summary><b>¿Tengo que instalarlo?</b></summary>

No. Guarda el archivo en una carpeta fija y ábrelo.

</details>

<details>
<summary><b>¿Por qué Windows puede mostrar una advertencia?</b></summary>

Porque el programa no tiene firma digital. La advertencia puede aparecer la primera vez que lo abres.

</details>

<details>
<summary><b>¿Cómo lo actualizo sin perder mis enlaces?</b></summary>

Cierra la aplicación, reemplaza el archivo por el nuevo y ábrelo. Tus enlaces y preferencias se conservan.

</details>

<details>
<summary><b>¿Puedo abrir todo lo de un proyecto a la vez?</b></summary>

Sí. Un espacio de trabajo reúne sus carpetas, archivos, programas y sitios web, y los abre con un clic.

</details>

<details>
<summary><b>¿Puedo pasar mi barra a otro equipo?</b></summary>

Sí. Exporta tu configuración en un solo archivo e impórtala en el otro equipo.

</details>

<details>
<summary><b>¿Qué pasa con mis datos?</b></summary>

Se guardan solo en tu equipo. La aplicación se conecta a internet para consultar si hay una versión nueva y para obtener los datos de los sitios web que agregas.

</details>

## Créditos

Los iconos de los menús y del panel son de [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons), © 2020 Microsoft Corporation, con [licencia MIT](https://github.com/microsoft/fluentui-system-icons/blob/main/LICENSE).

El logo de Windows es una marca de Microsoft. Aquí solo indica con qué sistema funciona la aplicación.

---
<p align="center">
  <a href="https://semilla.in">
    <img src="docs/semilla_logo.png" height="32" alt="Semilla">
  </a>
<br>
  <sub>Una iniciativa en pro de la educación desde un enfoque humanista,<br>
  apoyada en la tecnología, el arte y el diseño.</sub>
<br>
  <a href="https://semilla.in"><b>semilla.in</b></a>
</p>
