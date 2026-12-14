<div align="center">

<img src="docs/screenshots/cover.png" alt="PES KitLab EZ Edition: creación automática de kits + editor 3D" width="100%">

**Editor 3D completo ([PES KitLab](https://github.com/bacoinz/PES-KitLab)) + creación automática de kits (*Automatic…*) y soporte completo para clubes nuevos en Sider Kitserver.**<br>
Portable para **SP Football Life 2027** y **eFootball PES 2021**.

<a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/javierchileno33/PES-KitLab-EZ-EDITION?style=flat-square&label=download&color=22c55e&labelColor=16161d" alt="Latest release"></a> <a href="kitlab/LICENSE.md"><img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-22c55e?style=flat-square&labelColor=16161d" alt="License: PolyForm Noncommercial"></a> <img src="https://img.shields.io/badge/Windows-portable-22c55e?style=flat-square&logo=windows&logoColor=white&labelColor=16161d" alt="Windows portable"> <img src="https://img.shields.io/badge/Python%20%2B%20Tauri%202-PySide6%20%C2%B7%20Rust%20%C2%B7%20three.js-22c55e?style=flat-square&labelColor=16161d" alt="Python, PySide6, Tauri 2, Rust, three.js">

[Descargar](../../releases/latest) · [Qué agrega EZ Edition](#qué-agrega-ez-edition) · [PES KitLab (Base)](#pes-kitlab-incluido) · [Capturas](#capturas-de-pes-kitlab) · [Créditos y licencias](#créditos-y-licencias)

</div>

## Descarga

Bajar el último `EZ.KITMAKER.<versión>.exe` de [Releases](../../releases/latest) y ejecutarlo. No necesita instalación.

## Qué agrega EZ Edition

El programa abre **PES KitLab** junto con las herramientas externas que PES KitLab no incluye, e incorpora mejoras directas dentro del editor:

### Creación automática de kits (`General → Automatic…`)
- **Desde los colores del escudo o desde fotos:** en KitLab, abre un equipo y un uniforme, ve a la pestaña *General* → **Automatic…**. Crea el kit automáticamente con los colores del escudo o desde una foto de frente con fondo liso (la foto de espalda es opcional), con controles de ancho, alto y posición de la camiseta.
- **Edición directa del kit real del juego:** en la lista de equipos, el botón principal *Edit game kit* carga el kit real instalado (sponsors, logos y diseño).

### Mejoras integradas en el editor y exportación
- **Exportar / Importar `.psd` y `.xcf` (GIMP):** desde *This part only*, exporta e importa archivos Photoshop (`.psd`) o GIMP 3 (`.xcf`) con la capa de guía de bordes (*Edge guide*).
- **Fuentes TTF / OTF / WOFF sin instalar:** en *Numbers → Printing → Letters and numbers*, importa cualquier fuente sin instalarla en Windows (viaja dentro del proyecto `.kitlab`).
- **Fuentes por defecto para clubes sin licencia:** si un club ficticio no tiene texturas `_back` / `_leg` / `_name`, asigna automáticamente un set por defecto para evitar camisetas sin nombre o número.
- **Capas por pierna en shorts y medias:** opciones *Left leg only* y *Right leg only* en todas las capas de shorts y medias.

### Utilidades para Football Life y PES 2021
- **Detección automática de juego y Sider:** detecta **SP Football Life** (`content\kits`) y **PES 2021** (`content\kit-server` / `kserv.lua`) en todos los discos.
- **Registro automático de clubes nuevos:** registra clubes añadidos en `UniformParameter.bin` / `UniColor.bin` (sin esto `kits.lua` dice *"the team is unlicensed"*).
- **Fix kits of new clubs**, **Undo an install** (respaldo en `%APPDATA%\FLKitGenerator\history`) y **kit de prueba UV**.

## PES KitLab incluido

La base es **PES KitLab** (autor: [bacoinz](https://github.com/bacoinz/PES-KitLab)), un editor 3D completo basado en capas:
- **Editor por capas** con vista 3D en vivo y textura 2D simultánea (grupos, máscaras, 16 modos de fusión, costura y tela por capa, historial de hasta 300 pasos).
- **Diseños y cuellos:** rayas, franjas, degradados, paneles, 133 modelos de cuello, logos, sponsors, brazalete de capitán y editor de tipografía/números.
- **Exportación directa a Sider** (`SiderAddons\content\kits\FLOTPE\<tid>_<nombre>\<slot>\`), conservando los demás kits del club.

PES KitLab se copia al primer uso a `%APPDATA%\FLKitGenerator\kitlab` y guarda sus datos ahí (`KitCreatorData`). Está en inglés por defecto; el selector de idioma está en su *Settings*.

## Capturas de PES KitLab

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/recent.png" alt="Recent Kits: los últimos equipos guardados con vista 3D"></td>
    <td width="50%"><img src="docs/screenshots/teams.png" alt="Lista de equipos del juego y sus kits"></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/editor-3d.png" alt="Editor con vista 3D en tiempo real"></td>
    <td width="50%"><img src="docs/screenshots/editor-texture.png" alt="Vista de textura 2D"></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/designs.png" alt="Menú de diseños con previsualización 3D"></td>
  </tr>
</table>

## Créditos y licencias

**PES KitLab** es de **bacoinz** ([repo original](https://github.com/bacoinz/PES-KitLab)) y se usa bajo la licencia [PolyForm Noncommercial 1.0.0](kitlab/LICENSE.md): **solo uso no comercial** (no se puede vender ni usar comercialmente). Required Notice: Copyright 2026 bacoinz (https://github.com/bacoinz/PES-KitLab). Esta edición (carpeta `kitlab/`) solo cambia el idioma por defecto a inglés y desactiva la búsqueda automática de versiones del repo original; ver `kitlab/FORK-NOTICE.md` y `THIRD_PARTY.md`.

## Desarrollo

```bash
pip install -r requirements.txt
python app.py
# PES KitLab (Tauri 2, Node 22 + Rust): cd kitlab && npm ci && npx tauri build --no-bundle
# luego FL_KITGEN_KITLAB=kitlab/src-tauri/target/release/pes-kit-creator.exe python app.py
python -m unittest discover -s tests -t .
```

El núcleo `kitgen/core/` (`backup`, `cpk`, `ftex`, `gamefiles`, `kits`, `kitreg`, `pesdb`, `uniparam`) es copia idéntica del de `EZ MISC. EDITOR` y `EZ EDITOR` (doc 10 de `FL-PES-2021-CONOCIMIENTO`). Cada push a `main` compila el `.exe` y lo publica como última versión en Releases (versión en `VERSION`).
