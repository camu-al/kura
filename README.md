# 🎴 Kura – Gestor de colecciones y mazos TCG

![Status](https://img.shields.io/badge/Versión-1.9.0-blue)
![Category](https://img.shields.io/badge/Category-App_móvil_/_Coleccionismo-purple)
![Stack](https://img.shields.io/badge/Stack-React_Native_|_Expo_|_TypeScript-blue)
![Platform](https://img.shields.io/badge/Platform-Android_|_Web-green)

**蔵 Kura** es una aplicación gratuita para gestionar colecciones y mazos de **Magic: The Gathering**, **One Piece Card Game** y **Pokémon TCG**: busca cartas, organízalas en carpetas, monta mazos, escanéalas con la cámara y consulta su valor estimado.

**Sin cuentas ni registro.** Los datos se guardan en tu dispositivo.

---

## 📲 Instalar y actualizar

Elige tu dispositivo para ver la guía paso a paso:

| Dispositivo | Cómo se usa | Guía |
|-------------|-------------|------|
| 🤖 **Android** 7.0 o posterior | Aplicación (`kura.apk`, unos 87 MB) | [Instalar en Android](docs/instalar-android.md) |
| 🍎 **iPhone y iPad** | Versión web en la pantalla de inicio | [Usar en iPhone y iPad](docs/instalar-iphone.md) |
| 💻 **Ordenador** | Navegador, sin instalar nada | [Usar en el ordenador](docs/instalar-ordenador.md) |

## 🚀 Primeros pasos

1. **Elige un juego** en la pantalla de inicio.
2. **Añade cartas** buscándolas por nombre, importando una lista o con el escáner.
3. **Organízalas** en carpetas y monta tus mazos.
4. **Guarda una copia** de vez en cuando en **Ajustes → Datos y copias de seguridad**.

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
* Ficha de carta única: cantidad, zona y versión en la misma pantalla, con opción de deshacer.
* Tu propia foto en las cartas que no tienen imagen.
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

### 👥 Perfil y comunidad

* Perfil local, sin cuenta, con código de amigo.
* Compartir perfil, mazos, carpetas y listas mediante un archivo o un código QR: no hay servidor propio.
* Compartir automático (opcional, con tu cuenta de Google): tus amigos ven tus cambios sin que les envíes nada. El archivo vive en tu propio Google Drive. **En pruebas:** de momento solo pueden iniciar sesión las cuentas autorizadas.
* Comparador con tu colección y copia de un mazo recibido.

### 📈 Estadísticas y partidas

* Precio de cada versión (Normal, Holo, Reverse holo, Foil o arte alternativo) y tienda preferida.
* En Pokémon, detalle de Cardmarket: mínimo, tendencia, media y medias de 7 y 30 días.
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
| [TCGdex](https://tcgdex.dev) | Cartas y precios de Pokémon, en español e inglés |
| [Frankfurter](https://api.frankfurter.dev) | Tipo de cambio del BCE |
| [Google Drive](https://developers.google.com/drive) | Compartir automático entre amigos, solo si se activa |

Los precios son orientativos y dependen de estos servicios; pueden no coincidir con los de la tienda. One Piece solo tiene precios en dólares, convertibles a euros.

## ⚖️ Privacidad e información legal

La política de privacidad, los términos, el aviso legal y las licencias están dentro de la app, en **Ajustes → Acerca de y actualizaciones**.

Kura es gratuita e independiente. No está afiliada a Wizards of the Coast, The Pokémon Company, Nintendo ni Bandai; las marcas e imágenes pertenecen a sus propietarios. No es software de código abierto.

Los errores y sugerencias técnicas pueden contarse en [Issues](https://github.com/camu-al/kura/issues). Es un canal público: no incluyas datos personales.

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


