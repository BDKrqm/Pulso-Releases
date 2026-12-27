<div align="center">

[Español](README.md) · **English**

# Pulso

**Turn your handheld into a touchscreen control panel for your PC.**

Launch games, mute your mic, or turn down a single app without leaving your game.

**[Download for Windows](https://github.com/BDKrqm/Pulso-Releases/releases/latest/download/Pulso.exe)** · **[Download for Linux](https://github.com/BDKrqm/Pulso-Releases/releases/latest/download/pulso-linux-x86_64)** · [Release notes](https://github.com/BDKrqm/Pulso-Releases/releases/latest)

![Pulso dashboard with Firefox selected, touch controls and CPU, RAM and GPU graphs](imagenes/panel.png)

*Pulso 0.7.0 with sample data. Select an image to see it at full size. The app’s controls are in Spanish.*

</div>

## Put your handheld to work

Playing on your desktop? Keep your controls within reach on a **Steam Deck**, **ASUS ROG Ally**, or **MSI Claw**. Choose your download based on the operating system installed on the device.

| Operating system | What it does |
| --- | --- |
| **Linux x86_64** | Use your handheld as a remote over your local network. The game runs on your Windows PC. |
| **Windows 10 or 11 x64** | Control apps on the same desktop or handheld. This device can also receive commands from the Linux client. |

For remote control, run **Linux on the panel and Windows on the computer you want to control**. The handhelds above are examples. Compatibility can vary by distribution and hardware.

### Live · Swipe to switch apps

Swipe the first card left or right. The next three buttons change to match the selected app. Turn down Firefox while keeping your game and Discord call at full volume.

![Open programs and per-app volume controls in Live](imagenes/programas.png)

- **Tap Live** to see open windows. The eye icon controls which apps appear when you swipe. The gear lets you customize each app’s three buttons.
- **Collapse the row** with the arrow to direct supported controls to the active Windows window.
- **Check the bottom strip** for the time, current audio source, and CPU, memory, and GPU activity.

| App | Example actions |
| --- | --- |
| Firefox, Chrome and other supported browsers | Open frequently visited sites, switch tabs, adjust audio |
| Discord | Mute your mic, deafen, open the screen share picker |
| Notepad and supported editors | Find, save, copy, undo |
| File Explorer | Go up a folder, back or forward |
| Steam | Open the library or store |

Available actions depend on the controls each app exposes and the audio sessions Windows detects.

### One button, several gestures

| To… | Try this |
| --- | --- |
| Mute all audio | Tap **Volumen Global**. Tap again to restore the previous level. |
| Adjust volume | Hold and slide left or right. The farther you move from the center, the faster the level changes. |
| Arrange a window | Hold **Anclar ventana** and slide toward an edge or corner. Slide up to maximize or down to minimize. |
| Open a favorite site | Hold **Más visitados**, slide to a link and release. |

## Make it yours

| Choose actions for each app | Customize a button |
| :--- | :--- |
| ![Notepad actions](imagenes/live.png) | ![Button editor with a preview, name, photo, icon and color](imagenes/editor.png) |
| **Preview four themes** | **Organize your tabs** |
| ![Four theme previews](imagenes/temas.png) | ![Handheld layout at 1280 by 800](imagenes/portatil.png) |

Tap **Agregar** to add a shortcut. In **Editar**, hold a button and drag it onto another to swap them. The automatic grid grows with your shortcuts. Manual mode lets you reserve up to 48 slots per page.

- **Automations** can launch multiple programs together or trigger an accessible control in a Windows app.
- **Calculator** lets you copy the result or paste it directly into the active text field on the PC.
- **Companion** supports interactive game panels. A minimap or inventory needs a plugin and a compatible game mod to supply the data.

## Getting started

1. **On Windows**, download [Pulso.exe](https://github.com/BDKrqm/Pulso-Releases/releases/latest/download/Pulso.exe). Save it in a folder you can write to and launch it. You can use the panel locally right away.
2. **On your Linux handheld**, download [pulso-linux-x86_64](https://github.com/BDKrqm/Pulso-Releases/releases/latest/download/pulso-linux-x86_64). In desktop mode, mark it as executable and open it. In Dolphin, look under **Properties → Permissions**.
3. **Connect both devices to the same private network**. Pulso looks for your PC automatically. Compare the eight characters on both screens and approve only if they match.
4. **Test the connection** by tapping the microphone button on the handheld. Check the status on Windows, then tap again to restore it.

Pulso remembers approved devices and retries if the connection drops. One handheld can connect at a time. To revoke access, choose **Conectado → Olvidar equipos vinculados**.

> Only pair devices you trust. A paired device can run configured actions, see window titles in Live, and request that apps close.

### Updates

Pulso checks for updates at startup. You can also go to **Configuración → Actualizaciones**. Keep both devices up to date. Public downloads work without a GitHub account, GitHub CLI, or build tools.

On Windows, the **X** hides Pulso in the system tray. To quit, right-click the tray icon and choose **Salir de Pulso**.

[Browse all releases](https://github.com/BDKrqm/Pulso-Releases/releases)
