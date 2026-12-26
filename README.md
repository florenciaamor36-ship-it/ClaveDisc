<div align="center">
  <img src="assets/clave-disc-logo.png" width="144" alt="Logo original de Clave Disc">
  <h1>Clave Disc</h1>
  <p><strong>Reproductor de música para Android con streaming, descargas cifradas y un Discman analógico.</strong></p>
  <p>
    <img alt="Versión 1.1.0" src="https://img.shields.io/badge/versi%C3%B3n-1.1.0-E8C882?style=for-the-badge&labelColor=09090B">
    <img alt="Android 7 o posterior" src="https://img.shields.io/badge/Android-7%2B-E8C882?style=for-the-badge&logo=android&logoColor=09090B&labelColor=09090B">
    <a href="LICENSE"><img alt="Licencia GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-E8C882?style=for-the-badge&labelColor=09090B"></a>
  </p>
  <p>
    <a href="https://github.com/florenciaamor36-ship-it/ClaveDisc/releases/latest"><img alt="Descargar Clave Disc 1.1.0 para Android" src="https://img.shields.io/badge/Descargar%20APK-1.1.0-E8C882?style=for-the-badge&logo=android&logoColor=09090B&labelColor=09090B"></a>
  </p>
</div>

Clave Disc es una aplicación independiente para Android basada en [Elegant v14.0.7](https://github.com/darwinsin822/Elegant/releases/tag/v14.0.7). Usa el paquete `com.laclaveargentina.clavedisc`, por lo que puede instalarse junto a Elegant con su propia biblioteca, ajustes y descargas.

## Galería

<table>
  <tr>
    <td align="center" width="25%"><img src="assets/screenshots/elegant-disc-discman.jpg" width="220" alt="Reproductor Discman con anillo luminoso naranja"><br><sub><strong>Discman</strong><br>Anillo luminoso y diez colores</sub></td>
    <td align="center" width="25%"><img src="assets/screenshots/elegant-disc-home.jpg" width="220" alt="Pantalla de inicio con el tema Obsidian Gold"><br><sub><strong>Inicio</strong><br>Tema Obsidian Gold</sub></td>
    <td align="center" width="25%"><img src="assets/screenshots/elegant-disc-library.jpg" width="220" alt="Biblioteca en cuadrícula con listas de reproducción"><br><sub><strong>Biblioteca</strong><br>Listas, álbumes y mezclas</sub></td>
    <td align="center" width="25%"><img src="assets/screenshots/elegant-disc-vinyl.jpg" width="220" alt="Vinilo negro mate con degradado tomado de la carátula"><br><sub><strong>Vinilo</strong><br>Negro mate y fondo dinámico</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><img src="assets/screenshots/elegant-disc-picture-disc.jpg" width="220" alt="Disco de arte con carátula circular y brazo"><br><sub><strong>Disco de arte</strong><br>Carátula circular y brazo</sub></td>
    <td align="center" width="25%"><img src="assets/screenshots/elegant-disc-poster.jpg" width="220" alt="Estilo Póster con portada curva y letras"><br><sub><strong>Póster</strong><br>Portada curva y letras</sub></td>
    <td align="center" width="25%"><img src="assets/screenshots/elegant-disc-classic.jpg" width="220" alt="Reproductor clásico con carátula y controles"><br><sub><strong>Clásico</strong><br>Reproductor predeterminado</sub></td>
    <td align="center" width="25%"></td>
  </tr>
</table>

> **Edición independiente de La Clave Argentina**, basada en el proyecto Elegant Disc de DarwinSin y distribuida bajo GPL-3.0. No es un producto oficial de Spotify, YouTube ni Google. Conserva la licencia, avisos de autoría y créditos de las obras originales.

## Qué incluye

- **Discman:** vistoso reproductor negro con carátula giratoria, número de pista, controles físicos y paleta de diez colores. El color elegido se conserva entre sesiones.
- **Vinilo negro mate:** el disco usa negro mate por defecto y el fondo toma el color dominante de la carátula, con un degradado que se funde con el negro.
- **Estilos de reproductor:** cambia entre Discman, Vinilo, Disco de arte, Póster y Clásico desde el selector de estilos o el menú del reproductor.
- **Obsidian Gold:** tema de marca negro y dorado, disponible en **Ajustes → Apariencia**.
- **Audio Studio:** controles de giro y acabado del vinilo, ecualizador, ReplayGain, bucle A-B y monitor de pistas siguientes.
- **Música y biblioteca:** streaming, cola de reproducción, letras sincronizadas, radio, biblioteca de listas y reproducción sin conexión.
- **Descargas cifradas:** las transferencias se cifran por bloques con AES-256-GCM y una clave de Android Keystore. La pestaña **Descargas** permite revisar transferencias y reintentar errores. La biblioteca, las carátulas y la caché de reproducción opcional no forman parte de este cifrado.

## Descargar e instalar

| | |
| --- | --- |
| **Última versión** | 1.1.0 (`versionCode 2`) |
| **APK** | [ElegantDisc-android-1.1.0.apk](https://github.com/florenciaamor36-ship-it/ClaveDisc/releases/latest) · 31,73 MB |
| **Verificación** | `695f2d72bf399e71e5aede2d7f8d843044ec71a391bcf657f98cacb608149091` · [SHA256SUMS.txt](https://github.com/darwinsin822/ElegantDisc/releases/download/v1.1.0/SHA256SUMS.txt) |
| **Requisitos** | Android 7 o posterior · ARM64 y ARMv7 |
| **Paquete** | `com.laclaveargentina.clavedisc` |

También puedes consultar la [página de la versión 1.1.0](https://github.com/florenciaamor36-ship-it/ClaveDisc/releases/latest) o descargar siempre la [última versión publicada](https://github.com/florenciaamor36-ship-it/ClaveDisc/releases/latest).

El APK está firmado con el mismo certificado que la versión 1.0.0. Instálalo sobre la versión anterior sin desinstalarla para conservar tus descargas cifradas. Si borras los datos de la aplicación o desinstalas Clave Disc, tendrás que descargar el contenido otra vez.

## Compilar

```bash
git clone --recurse-submodules https://github.com/darwinsin822/ElegantDisc.git
cd ElegantDisc
```

Configura Eclipse Temurin 25, Android SDK 37.1 y la versión de NDK indicada en `gradle/libs.versions.toml`. Ejecuta `./gradlew :androidApp:assembleDebug` para obtener un APK de desarrollo. Para firmar `:androidApp:assembleRelease`, define `KEYSTORE_PATH`, `KEY_ALIAS`, `KEYSTORE_PASSWORD` y `KEY_PASSWORD` en el entorno. Las actualizaciones automáticas requieren que GitHub permita consultar las versiones publicadas sin autenticación.

Consulta los [cambios](CHANGELOG.md), el [formato de almacenamiento sin conexión](docs/audio-cache.md), la [guía de desarrollo](docs/development.md), las [comprobaciones](docs/checks.md), los [avisos](NOTICE) y la [licencia GPL-3.0](LICENSE).

## Créditos y licencia

Clave Disc es mantenido por [DarwinSin (Darwin Pinargote Franco)](https://github.com/darwinsin822) y deriva de Elegant v14.0.7. Integra y adapta componentes de los siguientes proyectos de código abierto bajo licencia **GNU GPL-3.0**. Esta tabla resume los créditos principales; los avisos de autoría y las licencias de terceros completos están en [NOTICE](NOTICE).

| Proyecto | Autor / Titular | Repositorio | Lo que aporta |
| --- | --- | --- | --- |
| **Elegant** | DarwinSin (Darwin Pinargote Franco) | [darwinsin822/Elegant](https://github.com/darwinsin822/Elegant) | Código base de Elegant v14.0.7 sobre el que se construye Clave Disc. Esta versión añade Discman, vinilo negro, Obsidian Gold, descargas cifradas AES-256-GCM y el paquete `com.laclaveargentina.clavedisc`. |
| **MetroSpot** | DarwinSin (Darwin Pinargote Franco) | [darwinsin822/MetroSpot](https://github.com/darwinsin822/MetroSpot) | Base de streaming InnerTubeX, descargas sin conexión multi-motor, radio en vivo, letras sincronizadas y arquitectura Kotlin Multiplatform. |
| **Metrolist** | Metrolist Project y colaboradores | [MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist) | Arquitectura Kotlin Multiplatform / Compose, base de datos, cola de reproducción y cliente de YouTube Music. |
| **InnerTune** | Zion Huang (`@z-huang`) y colaboradores | [z-huang/InnerTune](https://github.com/z-huang/InnerTune) | Antecesor de Metrolist en la cadena de derivación: cliente de YouTube Music y núcleo InnerTube originales. |
| **ReChord** | Marlon (`@dabestakoh`) y colaboradores | [dabestakoh/ReChord](https://github.com/dabestakoh/ReChord) | Inspiración visual e interfaz de los estilos Vinilo, Disco de arte y Póster, controles circulares flotantes y Audio Studio. Reimplementado y adaptado en Compose Multiplatform para Clave Disc. |
| **BitChord** | Kushagra Singh (`@kushagrasinghx`) y colaboradores | [kushagrasinghx/BitChord](https://github.com/kushagrasinghx/BitChord) | Fundación técnica upstream de ReChord en la cadena de derivación de conceptos de reproducción, letras y audio. |

El código y los recursos de Clave Disc se distribuyen bajo **GNU General Public License v3.0**; consulta [LICENSE](LICENSE). Cada componente de terceros conserva su licencia y aviso de copyright original. Clave Disc no está afiliado ni patrocinado por YouTube o Google.
