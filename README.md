# Nova TV by Óscar

**Launcher propio para Android TV**, hecho por Óscar ([@oscarsaab-blip](https://github.com/oscarsaab-blip)). Una pantalla de inicio limpia y rápida para cajas y televisores Android TV: tus apps y canales en tarjetas grandes, fondo que cambia con la hora y el tiempo, isla de música con ecualizador real, y actualización por internet desde la propia tele.

![Pantalla de inicio de Nova TV](img/inicio.png)

> Estas son **mis modificaciones** de Nova TV. El paquete es `com.novatv.launcher`.

---

## ✨ Qué trae

- **Tarjetas grandes** para tus apps y accesos favoritos, con fondos propios (imagen o vídeo) por tarjeta.
- **Fondo adaptativo**: cambia según la **hora** (amanecer, día, atardecer, noche) y según el **tiempo** de tu ciudad (sol, nubes, lluvia, nieve…).
- **Isla de música** arriba: muestra lo que suena con un **ecualizador real** de la salida de audio.
- **Carpetas** para agrupar apps, con nombre propio.
- **Tu nombre a mano**: pulsa el círculo de arriba a la derecha y escríbelo con el mando. El saludo pasa a «Hola, _nombre_» y el avatar muestra tu inicial.
- **El tiempo** de tu ciudad en una tarjeta, con la previsión de los próximos días.
- **Actualización por internet**: Nova se comprueba sola y puedes **buscar actualizaciones** desde la propia tele (abajo a la izquierda, en la versión).
- **Funciones de TV**: en un **televisor con entradas HDMI**, Nova añade sola una columna con las entradas y accesos de TV. En una caja (sin entradas HDMI) no aparece.

![Escribir tu nombre con el mando](img/nombre.png)

---

## 🎬 En acción

**Isla de música con ecualizador real.** Cuando suena música, aparece arriba lo que estás escuchando y un ecualizador que se mueve con el audio de verdad. En la **2.22** afiné el ecualizador midiendo el rango real de cada banda, así las barras de agudos (las de la derecha) ahora se mueven mucho más:

![Ecualizador de la isla de música](img/ecualizador.gif)

**Vídeo al enfocar la tarjeta** (edición *ultra*). Al moverte por las tarjetas, la que enfocas cobra vida con un vídeo de fondo:

![Vídeo al enfocar una tarjeta](img/video-al-enfocar.gif)

**Funciones de TV: entradas y vídeo al enfocar.** En un televisor, Nova añade sola la fila de **entradas** (TV, HDMI 1-4) y, al moverte por las tarjetas, la que enfocas cobra vida con vídeo:

![Entradas de TV y vídeo al enfocar una tarjeta](img/entradas-tv.gif)

---

## 📦 Ediciones — elige por la potencia del aparato

Son el **mismo Nova**, cambia solo cuánto mueve el fondo (para que vaya fino en aparatos flojos):

| Edición | Tamaño | Para qué |
|---|---|---|
| **lite** | ~1,5 MB | Fondo adaptativo, **sin** animación. Procesadores flojos. |
| **plus** | ~1,5 MB | Fondo **animado** (lluvia/nieve/nubes/rayos). Gama media. |
| **ultra** | ~19 MB | **Todo**: vídeo al enfocar + fondo animado. Cajas potentes y TV. |

Las tres se actualizan entre sí (mismo paquete): puedes pasar de una a otra sin desinstalar.

---

## ✅ Compatibilidad

- **Android TV 9 o superior** (API 28+).
- Cajas (TV box) y televisores Android TV.
- En televisores **con entradas HDMI** se activan solas las funciones de TV (columna de entradas).

---

## ⬇️ Instalación

1. En **[Releases](https://github.com/oscarsaab-blip/nova-tv/releases/latest)**, descarga el APK de tu edición: `NovaTV-by-Oscar-lite.apk`, `-plus.apk` o `-ultra.apk`.
2. Pásalo a la tele (USB, o descárgalo en ella) e instálalo. La primera vez tendrás que **permitir «instalar apps desconocidas»** al instalador que uses.
3. Ábrelo. Si quieres que arranque como pantalla de inicio, ponlo por defecto en los ajustes de Android TV.

> **⚠️ Si sale «Aplicación bloqueada para proteger tu dispositivo» (Google Play Protect)**
> Es normal al instalar una app de fuera de la Play Store; Nova no tiene nada malo. Pulsa **«Instalar de todos modos»** y seguirá.
>
> En **algunos aparatos más estrictos** el aviso solo te deja **«Entendido»** y cancela. En ese caso, desactiva el análisis antes de instalar:
> **Play Store → tu perfil (arriba a la derecha) → Play Protect → ⚙️ ajustes → apaga «Analizar apps con Play Protect»**.
> Vuelve a instalar el APK y ya te dejará. Luego puedes volver a activarlo si quieres.
>
> _Esto solo pasa en la **primera** instalación. Después, Nova se actualiza sola y Play Protect ya no molesta (una actualización de una app ya instalada no se bloquea)._

---

## 🔄 Actualizaciones

Nova mira si hay versión nueva **al arrancar** y lo avisa en la versión (abajo a la izquierda). Para buscarla a mano, **enfoca la versión y pulsa OK** → _Buscar actualizaciones_. Si hay una nueva, Nova la **descarga e instala** sola (tú solo confirmas). Como todas van firmadas igual, se instala **encima** de la que tengas sin perder tus ajustes.

![Buscar actualizaciones desde la tele](img/actualizar.png)

---

## 📒 Novedades

Mira cada versión en **[Releases](https://github.com/oscarsaab-blip/nova-tv/releases)** — ahí está lo que cambia en cada una.

---

_Proyecto personal de Óscar. Nombres y logotipos de terceros pertenecen a sus dueños._
