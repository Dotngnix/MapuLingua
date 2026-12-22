<p align="center"><img src="icono.png" width="128" alt="Ícono de MapuLingua"></p>

# MapuLingua — Traductor español ↔ mapudungun sin conexión

MapuLingua traduce entre español y mapudungun **en tu propio equipo, sin internet**: el texto que escribes nunca
sale de tu computador o teléfono. Usa un modelo neuronal entrenado especialmente para el mapudungun.

🌐 **Sitio web:** [dotngnix.github.io/MapuLingua](https://dotngnix.github.io/MapuLingua/) ·
☕ **[Invítame un café](https://paypal.me/dotngnix)**

Este repositorio solo contiene las **versiones publicadas** de las aplicaciones. Las aplicaciones revisan aquí si hay
una versión nueva y se actualizan solas (solo consultan el número de versión; no envían ningún dato tuyo).

## Descargar

Entra en **[Releases → la última versión](../../releases/latest)** y descarga el archivo de tu sistema:

| Sistema | Archivo | Cómo instalar |
|---------|---------|---------------|
| Windows 10/11 (64 bits) | `MapuLingua-windows-x64.zip` | Descomprime la carpeta donde quieras (por ejemplo en Documentos) y abre `MapuLingua.exe`. Si aparece «Windows protegió su PC», elige «Más información» → «Ejecutar de todas formas». |
| Linux (64 bits) | `MapuLingua-linux-x64.tar.gz` | `tar xzf MapuLingua-linux-x64.tar.gz` y ejecuta `MapuLingua/MapuLingua`. |
| Android 8 o superior | `MapuLingua-android.apk` (26 MB) | Abre el archivo en el teléfono y permite instalar aplicaciones de esta fuente. Al abrirla por primera vez descarga una sola vez el modelo de traducción (≈ 300 MB, mejor con Wi-Fi). |

Requisitos aproximados: 2 GB de RAM libres en PC y 3 GB de RAM en el teléfono; 1,5 GB de disco en PC y 1 GB en el
teléfono. La primera apertura tarda unos segundos mientras se carga el modelo.

## Modelos de traducción

La aplicación de escritorio trae un modelo incluido y funciona sin conexión desde el primer momento; la de Android lo descarga una sola vez al abrirla por primera vez (así la APK pesa solo 26 MB) y después traduce sin conexión. En **Modelos** (pestaña en
el escritorio, botón del chip en Android) puedes ver otros modelos: la aplicación mira la memoria de tu equipo **en
el propio equipo** y te recomienda el que mejor calidad da sin ponerlo lento. Los modelos se descargan de la versión
[`modelos`](../../releases/tag/modelos) de este repositorio, cifrados y con su firma comprobada.

| Modelo | Para | Calidad (chrF++ es→mapu / mapu→es) | Velocidad | Memoria |
|--------|------|-----------------------------------|-----------|---------|
| `MDL_high` | Windows y Linux (incluido) | 41,0 / 49,8 | 75 ms por oración | 0,8 GB |
| `MDL_low` | PC con poca memoria | 41,0 / 48,1 | 29 ms | 0,5 GB |
| `MDL_mobile_low` | Android (incluido) | 41,5 / 48,4 | 39 ms | 0,6 GB |
| `MDL_mobile_high` | Android con más memoria | 40,9 / 49,1 | 112 ms | 0,9 GB |

## Actualizaciones

- **Windows y Linux:** al abrir, la aplicación avisa si hay una versión nueva; con «Actualizar» la descarga, se
  cierra y se vuelve a abrir ya actualizada. Instálala en una carpeta donde tu usuario pueda escribir.
- **Android:** al abrir, la aplicación avisa si hay una versión nueva y abre el instalador del sistema.

## Autoría y licencias

**Los modelos de traducción fueron creados y entrenados por dotnginx** ([github.com/Dotngnix](https://github.com/Dotngnix))
y se distribuyen bajo la licencia
[Creative Commons Atribución-NoComercial-CompartirIgual 4.0 (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es):

- Si usas los modelos (o algo entrenado a partir de ellos), debes indicar de forma visible:
  «Modelos de traducción español ↔ mapudungun creados por dotnginx (MapuLingua), CC BY-NC-SA 4.0».
- No se permite el uso comercial.
- Las obras derivadas deben compartirse con la misma licencia.

El texto completo está en [`LICENCIA_MODELOS.txt`](LICENCIA_MODELOS.txt). Las aplicaciones se distribuyen bajo la
[Licencia Apache 2.0](LICENSE); toda redistribución debe conservar el aviso de autoría de [`NOTICE`](NOTICE). Los
componentes de terceros que incluyen (con sus licencias) se listan en `LICENCIAS_TERCEROS.txt`, dentro de cada
paquete de escritorio, y en «Acerca de» de la app Android.

Fuentes de los modelos: NLLB-200 de Meta AI (CC BY-NC 4.0); corpus AVENUE de Duan et al. (2020), «A Resource for
Computational Experiments on Mapudungun» (CC BY-NC-SA 3.0); diccionarios de Febres (1846), Valdivia (1606),
Augusta (1916) y D. Araya (CC BY-SA 4.0).

## Apoya el proyecto

MapuLingua es gratuito y sin publicidad, fruto de años de investigación. Si te sirve, puedes apoyar su desarrollo
(más datos y mejores modelos):

<p align="center"><a href="https://paypal.me/dotngnix"><b>☕ Invítame un café</b></a></p>

> Las traducciones automáticas pueden tener errores. Cuando sea importante, revísalas con hablantes de mapudungun.
