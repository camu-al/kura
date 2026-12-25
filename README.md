# 🎴 Kura – Gestor de colecciones y mazos TCG

![Status](https://img.shields.io/badge/Versión-1.4.0-blue)
![Category](https://img.shields.io/badge/Category-App_móvil_/_Coleccionismo-purple)
![Stack](https://img.shields.io/badge/Stack-React_Native_|_Expo_|_TypeScript-blue)
![Platform](https://img.shields.io/badge/Platform-Android_|_Web-green)

**Kura** (蔵, «almacén») es una aplicación gratuita para gestionar colecciones y mazos de **Magic: The Gathering**, **One Piece Card Game** y **Pokémon TCG**: busca cartas, organízalas en carpetas, monta mazos, escanéalas con la cámara y consulta su valor estimado.

**Sin cuentas ni registro.** Los datos se guardan en tu dispositivo.

> 📦 **Descarga:** [última versión para Android](https://github.com/camu-al/kura/releases/latest) (archivo `kura.apk`) · 💻 **En ordenador:** [abrir Kura en el navegador](https://kura-tcg.pages.dev/). Consulta [cómo instalar y actualizar](#-instalar-y-actualizar).

> 💾 **Tus datos:** no se sincronizan entre dispositivos. Para conservarlos o trasladarlos, crea una copia en **Ajustes → Datos**. Desinstalar la aplicación los elimina.

---

## 📲 Instalar y actualizar

La aplicación es para **Android** 7.0 o posterior (ocupa unos 86 MB la descarga). En ordenador se usa desde el navegador, sin instalar nada. No hay versión para iPhone.

### En ordenador

Abre [kura-tcg.pages.dev](https://kura-tcg.pages.dev/) en el navegador y guárdalo en favoritos.

- Los datos se guardan en ese navegador y **no se sincronizan** con el móvil. Para pasarlos, crea una copia en **Ajustes → Datos** y restáurala en el otro.
- Si borras los datos del navegador, se pierden: haz una copia de vez en cuando.
- El escáner del navegador es más sencillo que el de Android: hay que encajar la carta en el marco.
- Usa una sola pestaña a la vez.

### Primera instalación en Android

1. En el móvil, abre [la última versión](https://github.com/camu-al/kura/releases/latest).
2. En **Assets**, pulsa `kura.apk` para descargarlo.
3. Abre el archivo descargado.
4. Si Android lo pide, permite **instalar aplicaciones desconocidas** para el navegador o el gestor de archivos que estés usando, y vuelve atrás.
5. Pulsa **Instalar** y abre Kura.

Android puede avisar de que la aplicación no viene de Google Play. Descarga Kura únicamente desde este repositorio.

### Actualizar

Kura comprueba al abrirse si hay una versión nueva. También puedes mirarlo en **Ajustes → Datos → Actualizaciones**.

1. Haz una copia de seguridad en **Ajustes → Datos**.
2. Pulsa **Descargar**.
3. Abre el APK y confirma **Actualizar**. **No desinstales la aplicación:** tus datos se conservan.

### Si algo falla

| Problema | Qué hacer |
|----------|-----------|
| «Aplicación no instalada» | Comprueba que queda espacio libre. Si tenías una versión de prueba anterior, puede estar firmada de otra forma: haz una copia de seguridad, desinstálala e instala de nuevo. |
| No avisa de una versión nueva | Revisa la conexión y mira en **Ajustes → Datos → Actualizaciones**. |
| La cámara no abre | En los ajustes de Android, da permiso de cámara a Kura. |

## 🚀 Primeros pasos

1. **Elige un juego** en la pantalla de inicio.
2. **Añade cartas** buscándolas por nombre, importando una lista o con el escáner.
3. **Organízalas** en carpetas y monta tus mazos.
4. **Guarda una copia** de vez en cuando en **Ajustes → Datos**.

---

## 🎯 Propósito del Proyecto

El objetivo de Kura es reunir en un solo lugar la colección física de varios juegos de cartas, con tres pilares:

* **Colección:** saber qué cartas tienes, cuántas, en qué estado y dónde están.
* **Mazos:** construirlos con las reglas de cada juego y ver qué cartas te faltan.
* **Valor:** seguir el precio estimado y su evolución.

## 🃏 Funcionalidades Principales

### 📚 Colección

* Búsqueda de cartas por juego, con filtros y elección de impresión.
* Carpetas y subcarpetas, con cantidad, acabado, estado, idioma, precio, etiquetas y notas por copia.
* Listas de cartas deseadas, con lo que ya tienes y lo que te falta.
* Importación desde CSV (Kura, ManaBox, Moxfield), JSON y listas de texto; exportación a CSV, JSON y TXT.

### 🧩 Mazos

* Validación según el juego y el formato.
* Vistas en pilas, lista, cuadrícula y galería.
* Curva de coste, distribución de colores y cartas que faltan.
* Versiones guardadas, duplicado y exportación.

### 📷 Escáner

* Reconoce cartas de **Magic**, **One Piece** y **Pokémon** por su imagen, sin tener que centrarlas.
* Añade sola la carta cuando no hay duda, con sonido, vibración y opción de deshacer.
* Si no puede decidir la impresión, muestra alternativas en lugar de adivinar.
* Lista editable antes de guardar: copias, acabado, estado, idioma, impresión y total estimado.
* El reconocimiento se hace en el propio dispositivo.
* Las ediciones que salgan después de la versión instalada no se reconocen por imagen hasta actualizar la aplicación.

### 📈 Estadísticas y partidas

* Precio de cada versión (Normal, Holo, Reverse holo, Foil o arte alternativo) y tienda preferida.
* Valor estimado, cartas únicas y duplicadas, rareza, color y tipo.
* Historial de valor y progreso por edición (Magic).
* Contador de vidas para 2 a 6 jugadores, con daño de comandante y contadores.

---

## 📐 Arquitectura del Sistema

Cada juego tiene su propio módulo de reglas y búsqueda; la interfaz y los datos son comunes.

```mermaid
graph TD
    A["UI - React Native + Expo Router"] --> B["Servicios"]
    B --> C["Juegos: Magic, One Piece, Pokémon"]
    B --> D["Repositorios"]
    D --> E["SQLite en el dispositivo"]
    C --> F["APIs públicas de cartas y precios"]
    A --> G["Escáner: cámara, reconocimiento por imagen y OCR"]
    G --> B

    style A fill:#2563EB,stroke:#333,color:#fff
    style B fill:#6366F1,stroke:#333,color:#fff
    style C fill:#0F766E,stroke:#333,color:#fff
    style D fill:#0284C7,stroke:#333,color:#fff
    style E fill:#D97706,stroke:#333,color:#fff
    style F fill:#475569,stroke:#333,color:#fff
    style G fill:#7C3AED,stroke:#333,color:#fff
```

## 🛠️ Stack Tecnológico

| Categoría | Herramientas / Tecnologías |
|-----------|----------------------------|
| **Lenguaje** | TypeScript |
| **Aplicación** | React Native, Expo, Expo Router |
| **Persistencia** | SQLite (expo-sqlite) |
| **Escáner** | CameraX, ONNX Runtime y ML Kit en Android; Tesseract.js en web |
| **Testing** | node:test |
| **Calidad de código** | TypeScript, ESLint |
| **Distribución** | APK firmado en GitHub Releases y web en Cloudflare Pages |

## 🔗 Fuentes de Datos

| Fuente | Uso |
|--------|-----|
| [Scryfall](https://scryfall.com/docs/api) | Cartas, legalidad y precios de Magic |
| [OPTCG API](https://optcgapi.com) | Cartas y precios de One Piece |
| [TCGdex](https://tcgdex.dev) | Cartas de Pokémon en español y sus precios |
| [Pokémon TCG API](https://docs.pokemontcg.io) | Reserva si TCGdex no responde (en inglés) |
| [Frankfurter](https://api.frankfurter.dev) | Tipo de cambio del BCE |

Los precios son orientativos y dependen de estos servicios; pueden no coincidir con los de la tienda. One Piece solo tiene precios en dólares, convertibles a euros.

## 📸 Galería

<table align="center">
  <tr>
    <td valign="top" align="center">
      <img src="docs/screenshots/inicio.png" width="420" alt="Inicio" /><br>
      <sub>Inicio</sub>
    </td>
    <td valign="top" align="center">
      <img src="docs/screenshots/mazo.png" width="420" alt="Editor de mazos" /><br>
      <sub>Editor de mazos</sub>
    </td>
  </tr>
  <tr>
    <td valign="top" align="center" colspan="2">
      <img src="docs/screenshots/estadisticas.png" width="420" alt="Estadísticas" /><br>
      <sub>Estadísticas</sub>
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <td valign="top" align="center">
      <img src="docs/screenshots/movil-inicio.png" width="240" alt="Inicio en móvil" /><br>
      <sub>Inicio</sub>
    </td>
    <td valign="top" align="center">
      <img src="docs/screenshots/movil-carpeta.png" width="240" alt="Carpeta en móvil" /><br>
      <sub>Carpeta</sub>
    </td>
    <td valign="top" align="center">
      <img src="docs/screenshots/movil-vidas.png" width="240" alt="Contador de vidas" /><br>
      <sub>Contador de vidas</sub>
    </td>
  </tr>
</table>

---

## 🔄 Estado del Proyecto

Kura está **en desarrollo activo**. Versión actual: **1.4.0**.

Próximos pasos:

- [ ] Historial de compras y ganancias.
- [ ] Prioridad y precio objetivo en la lista de deseos.

## ⚖️ Aviso Legal

**Kura es un proyecto de aficionado, gratuito y no oficial.** No está afiliado, patrocinado ni respaldado por Wizards of the Coast, Bandai, Shueisha, Toei Animation, The Pokémon Company, Nintendo, Game Freak ni Creatures.

*Magic: The Gathering*, *One Piece Card Game* y *Pokémon*, junto con sus cartas, ilustraciones, nombres y logotipos, pertenecen a sus respectivos titulares.

---

## 👤 Contacto

<div align="left">
  <a href="https://www.linkedin.com/in/camu-al/" target="_blank">
    <img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&style=flat" height="40" alt="LinkedIn" />
  </a>
  <a href="mailto:camudeveloper@gmail.com">
    <img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&style=flat" height="40" alt="Email" />
  </a>
</div>
