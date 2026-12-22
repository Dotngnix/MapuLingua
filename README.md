# MapuLingua — Traductor español ↔ mapudungun sin conexión

MapuLingua traduce entre español y mapudungun **en tu propio equipo, sin internet**: el texto que escribes nunca
sale de tu computador o teléfono. Usa un modelo neuronal entrenado especialmente para el mapudungun.

Este repositorio solo contiene las **versiones publicadas** de las aplicaciones. Las aplicaciones revisan aquí si hay
una versión nueva y se actualizan solas (solo consultan el número de versión; no envían ningún dato tuyo).

## Descargar

Entra en **[Releases → la última versión](../../releases/latest)** y descarga el archivo de tu sistema:

| Sistema | Archivo | Cómo instalar |
|---------|---------|---------------|
| Windows 10/11 (64 bits) | `MapuLingua-windows-x64.zip` | Descomprime la carpeta donde quieras (por ejemplo en Documentos) y abre `MapuLingua.exe`. |
| Linux (64 bits) | `MapuLingua-linux-x64.tar.gz` | `tar xzf MapuLingua-linux-x64.tar.gz` y ejecuta `MapuLingua/MapuLingua`. |
| Android 8 o superior | `MapuLingua-android.apk` | Abre el archivo en el teléfono y permite instalar aplicaciones de esta fuente. |

Requisitos aproximados: 2 GB de RAM libres en PC y 3 GB de RAM en el teléfono; 1,5 GB de disco en PC y 1 GB en el
teléfono. La primera apertura tarda unos segundos mientras se carga el modelo.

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

> Las traducciones automáticas pueden tener errores. Cuando sea importante, revísalas con hablantes de mapudungun.
