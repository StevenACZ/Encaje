<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="Icono de Encaje">
</p>
<h1 align="center">Encaje</h1>
<p align="center">Las ventanas de tu Mac, en las zonas que tú dibujas.</p>
<p align="center"><a href="README.md">English</a> &nbsp; <strong>Español</strong></p>
<p align="center">
  <a href="https://github.com/StevenACZ/Encaje/releases/latest"><img src="https://img.shields.io/github/v/release/StevenACZ/Encaje?label=versi%C3%B3n&color=2563eb" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-4b5563?logo=apple&logoColor=white" alt="macOS 14 o posterior">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-16a34a" alt="Licencia MIT"></a>
  <a href="https://github.com/StevenACZ/Encaje"><img src="https://img.shields.io/github/stars/StevenACZ/Encaje?label=estrellas&color=f59e0b" alt="Estrellas en GitHub"></a>
</p>
<p align="center">
  <a href="https://github.com/StevenACZ/Encaje/releases/latest"><img src="https://img.shields.io/badge/Descargar_para_Mac-2563eb?style=for-the-badge&logo=apple&logoColor=white" alt="Descargar para Mac"></a>
  <a href="https://encaje.stevenacz.com/es/"><img src="https://img.shields.io/badge/Sitio_web-4b5563?style=for-the-badge" alt="Sitio web"></a>
</p>

<p align="center">
  <img src="docs/images/demo.webp" width="760" alt="Cuatro ventanas que van a sus zonas con los atajos de Encaje">
</p>

## Funciones

- **Dibuja tus zonas:** arrastra sobre una cuadrícula para elegir dónde va cada ventana, o indica celdas exactas.
- **Tus atajos:** combina Command, Option, Control y Shift con cualquier tecla.
- **Varios monitores:** repite un atajo y la ventana sigue en el monitor de al lado.
- **Espacios de trabajo:** guarda dónde están tus ventanas y devuelve a su lugar las que sigan abiertas.
- **Movimiento suave:** las ventanas se deslizan a su sitio en una quinta de segundo. Puedes apagarlo.
- **Pausa o excluye apps** cuando necesites esas teclas para otra cosa.
- **Inglés y español:** sigue el idioma del sistema, o eliges uno en Preferencias.

### Atajos de fábrica

| Atajo | Zona |
| --- | --- |
| `Shift + Q`, `W`, `E` | Superior izquierda, área superior, superior derecha |
| `Shift + A`, `S`, `D` | Izquierda, maximizar, derecha |
| `Shift + Z`, `X`, `C` | Inferior izquierda, área inferior, inferior derecha |

> **Ten en cuenta:** con Encaje activo, estos atajos reemplazan a esas mayúsculas: Shift + Q mueve una ventana en vez de escribir Q. Cámbialos, pausa Encaje o excluye las apps donde necesites esas teclas.

## Instalación

Necesitas una Mac con Apple Silicon (M1 o posterior) y macOS 14 o posterior.

**Descarga:** baja el DMG de la [última versión](https://github.com/StevenACZ/Encaje/releases/latest), ábrelo y arrastra Encaje a Aplicaciones. Está firmado y notarizado.

**Homebrew:**

```sh
brew tap stevenacz/tap
brew trust stevenacz/tap
brew install --cask encaje
```

Encaje busca versiones nuevas en GitHub cada 30 minutos y cuando tu Mac despierta. Las instalas con un clic y puedes apagar la búsqueda en Preferencias.

## Permisos

- **Accesibilidad:** para mover ventanas y escuchar tus atajos. Una guía te lleva ahí la primera vez.
- Nunca pide Grabación de pantalla, Micrófono, Acceso total al disco ni Automatización.

## Privacidad

Sin analíticas y sin cuenta. Tus zonas, nombres y ajustes se quedan en tu Mac. La única conexión es la búsqueda de versiones en GitHub.

## Compilar desde el código

Necesitas Swift 6.

```sh
git clone https://github.com/StevenACZ/Encaje.git
cd Encaje
swift test
swift build -c release --product Encaje
```

`make install-dev` instala una copia firmada en `/Applications` y necesita una identidad Apple Development.

## Más información

- [Zonas, monitores y espacios de trabajo](docs/guide.es.md)
- [Guía de desarrollo](docs/development.md) (en inglés)
- [Validación](docs/validation.md) (en inglés)
- [Lista de publicación](docs/releasing.md) (en inglés)
- [Cambios](CHANGELOG.md), [contribuir](CONTRIBUTING.md) y [seguridad](SECURITY.md) (en inglés)

## Licencia

[MIT](LICENSE)

Los [avisos de terceros](THIRD_PARTY_NOTICES.md) cubren Sparkle y el controlador de actualizaciones adaptado (en inglés).
