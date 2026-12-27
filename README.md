<div align="center">

# Pulso

**Convertí tu Legion Go en un panel táctil para tu PC.**

Abrí juegos, silenciá el micrófono y ajustá el volumen de una sola aplicación sin salir de la partida.

**[Descargar para Windows](https://github.com/BDKrqm/Pulso-Releases/releases/latest/download/Pulso.exe)** · **[Descargar para CachyOS](https://github.com/BDKrqm/Pulso-Releases/releases/latest/download/pulso-linux-x86_64)** · [Novedades](https://github.com/BDKrqm/Pulso-Releases/releases/latest)

![Panel de Pulso con Firefox seleccionado, controles táctiles y gráficos de CPU, RAM y GPU](imagenes/panel.png)

*Interfaz de Pulso 0.7.0 con datos de ejemplo. Abrí cualquier imagen para verla en detalle.*

</div>

## Una pantalla para controlar tu PC

Pulso funciona directamente en Windows. Si tenés una Legion Go con CachyOS, podés usarla como control remoto por la red local. La PC ejecuta las acciones y envía al panel los estados de los botones, las ventanas y los niveles de audio. El juego sigue en la pantalla de la PC.

### Live · Elegí la aplicación con un gesto

Deslizá la primera tarjeta hacia los lados. Los tres botones que la acompañan cambian con la aplicación. Por ejemplo, podés bajar el volumen de Firefox mientras seguís escuchando el juego y a tus amigos en Discord.

![Live muestra los programas abiertos junto al mezclador de audio por aplicación](imagenes/programas.png)

- **Tocá Live** para abrir la lista de ventanas. El ojo elige qué programas aparecen al deslizar. El engranaje personaliza los tres botones de cada programa.
- **Plegá la fila** con la flecha para dirigir los controles compatibles a la ventana activa de Windows.
- **Consultá el widget inferior** para ver la hora, qué aplicación está emitiendo sonido y cómo cambia el uso de CPU, RAM y GPU.

| Aplicación | Ejemplos de controles |
| --- | --- |
| Firefox, Chrome y otros navegadores compatibles | Abrir sitios frecuentes, cambiar de pestaña y ajustar el audio |
| Discord | Silenciar el micrófono, ensordecer y abrir el selector para compartir pantalla |
| Bloc de notas y editores compatibles | Buscar, guardar, copiar y deshacer |
| Explorador de archivos | Subir una carpeta, ir atrás o avanzar |
| Steam | Abrir la biblioteca o la tienda |

La disponibilidad depende de los controles que exponga cada aplicación y de las sesiones de audio que detecte Windows.

### Un botón, varios gestos

| Para… | Hacé esto |
| --- | --- |
| Silenciar todo | Tocá **Volumen Global**. Otro toque recupera el sonido. |
| Ajustar el volumen | Mantené presionado y deslizá a izquierda o derecha. Cuanto más te alejás del centro, más rápido cambia. |
| Ordenar ventanas | Con **Anclar ventana**, deslizá hacia un lateral o una esquina. Arriba maximiza y abajo minimiza. |
| Abrir un sitio frecuente | Mantené **Más visitados**, deslizá hasta el enlace y soltá. |

## Armá tu propio panel

| Elegí las acciones de cada aplicación | Personalizá cada botón |
| :--- | :--- |
| ![Configuración de las acciones del Bloc de notas](imagenes/live.png) | ![Editor con vista previa, nombre, foto, icono y color](imagenes/editor.png) |
| **Probá cuatro temas** | **Organizá tus pestañas** |
| ![Vistas previas de Pulso, Negro, Océano y Nebulosa](imagenes/temas.png) | ![Vista de la grilla en 1280 por 800](imagenes/portatil.png) |

Tocá **Agregar** para crear un acceso. En **Editar**, mantené un botón y arrastralo sobre otro para intercambiarlos. La grilla automática crece con tus accesos. En modo manual podés reservar hasta 48 espacios por página.

- **Automatizaciones** para abrir varios programas juntos o accionar un control accesible de una aplicación de Windows.
- **Calculadora** para copiar el resultado o pegarlo directamente donde estás escribiendo en la PC.
- **Companion** para instalar paneles interactivos de juegos. Un minimapa o inventario necesita un plugin y un mod compatible que le envíe los datos.

## Cómo empezar

1. **En la PC**, descargá [Pulso.exe](https://github.com/BDKrqm/Pulso-Releases/releases/latest/download/Pulso.exe) para Windows 10 u 11 de 64 bits. Guardalo en una carpeta de usuario y abrilo. Ya podés usar el panel localmente.
2. **En la Legion Go**, descargá [pulso-linux-x86_64](https://github.com/BDKrqm/Pulso-Releases/releases/latest/download/pulso-linux-x86_64). En Dolphin, abrí **Propiedades → Permisos**, habilitá la ejecución y abrí el archivo.
3. **Conectá ambos equipos a la misma red privada**. Pulso busca la PC automáticamente. Compará los ocho caracteres de las dos pantallas y aprobá la conexión solo si coinciden.
4. **Probá la conexión** tocando una vez el micrófono en la Legion Go. Comprobá el cambio de estado en Windows y volvé a tocarlo para restaurarlo.

La aprobación queda guardada y Pulso vuelve a buscar la PC si pierde la conexión. Podés vincular una consola a la vez. Para revocar el acceso, entrá en **Conectado → Olvidar equipos vinculados**.

> Vinculá únicamente equipos de confianza. La consola puede ejecutar las acciones configuradas, ver títulos de ventanas en Live y solicitar el cierre de aplicaciones.

### Actualizaciones

Pulso busca nuevas versiones al iniciar. También podés entrar en **Configuración → Actualizaciones**. Mantené ambos equipos al día. Las descargas son públicas y funcionan sin cuenta de GitHub, GitHub CLI ni herramientas de compilación.

En Windows, la **X** deja Pulso en segundo plano. Para cerrarlo por completo, hacé clic derecho en su icono de la bandeja y elegí **Salir de Pulso**.

[Ver todas las versiones](https://github.com/BDKrqm/Pulso-Releases/releases)
