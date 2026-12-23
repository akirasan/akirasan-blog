---
layout: ../../layouts/post.astro
title: "LEDuCubESP32 v2: cómo la co-creación con IA ha resucitado mi cubo LED de 2025"
pubDate: 2026-12-23
description: "De un montaje artesanal de 384 LEDs con efectos planos en febrero de 2025 a un motor 3D real a 50 FPS con 9 efectos volumétricos y portal web Wi-Fi."
author: "akirasan"
isPinned: false
excerpt: "De un montaje artesanal de 384 LEDs con efectos planos en febrero de 2025 a un motor 3D real a 50 FPS con 9 efectos volumétricos y portal web Wi-Fi."
image:
  src: "/images/2026-12-23-leducubesp32-portada.webp"
  alt: "Cubo LED 3D LEDuCubESP32 sobre mesa de madera junto al portal web móvil"
tags: ["ESP32", "NeoPixel", "Impresion3D", "FreeCAD", "IA", "DIY", "maker", "PlatformIO"]
---

De un montaje artesanal de 384 LEDs con efectos planos en febrero de 2025 a un motor 3D real a 50 FPS con 9 efectos volumétricos y portal web Wi-Fi.

Allá por **febrero de 2025** me dio por montar un cacharro al que le tenía muchas ganas: unir **6 matrices LED 8×8 WS2812B (384 LEDs en total)** en forma de cubo, diseñando yo mismo los anclajes interiores en FreeCAD y metiendo un diminuto **ESP32-C3 SuperMini** dentro de la base impresa en 3D.

El hardware quedó resultón, pero siendo sinceros... el firmware inicial se me quedó a medias. A base de tablas a mano en papel y tirando de la librería `WS2812FX`, cada cara hacía un poco la guerra por su cuenta y cualquier cambio de efecto obligaba a enchufar el USB y recompilar. Así que estos días decidí volver a subir el cubo a la mesa y ver hasta dónde podíamos llevarlo haciendo una **refactorización a fondo en co-creación con IA**. ¡Vamos al lío!!!

![](/images/2026-12-23-leducubesp32-portada.webp)

### Febrero de 2025: del papel con boli azul a la impresora 3D

La primera parte fue puro cacharreo de taller. Unir seis placas cuadradas rígidas sin que se desmonte todo al tocarlo tiene su miga, así que tiré de **FreeCAD** para diseñar unas piezas interiores con encaje tipo *click* en las esquinas y una base cilíndrica inclinada (`base_v2.3mf`) que sostiene el cubo por un vértice y deja el ESP32-C3 SuperMini escondido por debajo con el puerto USB-C accesible.

En el lado del software, me tocó sacar hoja y boli azul para numerar las 6 caras (`F1` a `F6`) y cablear las 6 matrices en cadena (`DOUT` -> `DIN`) hacia el `GPIO 1`.

![](/images/2026-12-23-leducubesp32-01-origen-2025.webp)

![](/images/2026-12-23-leducubesp32-02-hardware-3d.webp)

El resultado inicial funcionaba y lucía en el escritorio, pero las limitaciones cantaban rápido:

* **Sin geometría 3D real:** usaba arrays gigantes a mano (`cara[6][2]`, `filas[16][32]`) y segmentos independientes en `WS2812FX`. Las animaciones no "cruzaban" de verdad de una cara a otra.
* **Cero control inalámbrico:** ni Wi-Fi, ni brillo regulable en caliente, ni selector de modos.
* **Código monolítico:** todo metido en tres archivos grandes difíciles de mantener.

### El salto a v2 con co-creación de IA: geometría `(x, y, z)` real

Aquí es donde la co-creación con IA marca una diferencia abismal. En lugar de parchear el código viejo, planteamos la arquitectura desde cero con una regla clara: **fuera `WS2812FX` y `AsyncTaskLib`**, nos quedamos únicamente con `Adafruit NeoPixel` y construimos un motor 3D propio en C++ limpio.

El primer paso fue crear un firmware dedicado de diagnóstico (`pio run -e diagnostico`, en `src/diagnostico.cpp`) que enciende esquinas de referencia en cada panel para medir sin errores la orientación física real de las 6 matrices: las cuatro caras laterales van a `0°` progresivas y tanto la base como la tapa superior van rotadas `180°`.

Con esa orientación anotada en `src/orientacion_cubo.txt`, el nuevo módulo `src/cube_geometry.cpp` precalcula al arrancar una tabla exacta con las coordenadas **3D `(x, y, z)` de `-4` a `+4`** para cada uno de los **384 LEDs**, además de anillos continuos alrededor de los tres ejes (`ringX`, `ringY`, `ringZ`):

```cpp
struct Vec3f {
  float x; // -4..+4  (LEFT -> RIGHT)
  float y; // -4..+4  (BOTTOM -> TOP)
  float z; // -4..+4  (BACK -> FRONT)
};
```

A partir de ahí, escribir efectos volumétricos a **~50 FPS** deja de ser un dolor de cabeza con índices sueltos y pasa a ser pura matemática 3D:

* **Arcoiris 3D** y **Plasma 3D:** ondas y gradientes suaves que envuelven las 6 caras sin cortes.
* **Planos X-Y-Z** y **Anillos 3D:** planos de luz y anillos orbitando el volumen completo cruzando aristas y vértices al milímetro.
* **Fuego 3D**, **Lluvia 3D**, **Pulso Esfera 3D** y **Estrellas 3D:** efectos dinámicos con control de velocidad suave.
* **Test Geometría 3D:** escena de calibración rápida para comprobar la continuidad entre caras.

![](/images/2026-12-23-leducubesp32-04-efectos-3d.webp)

### Portal web Wi-Fi integrado (sin instalar ninguna app)

La guinda del pastel era olvidarse del cable USB para cambiar efectos. El nuevo módulo `src/web_portal.cpp` embebe toda la interfaz móvil en `PROGMEM` y gestiona la conectividad automáticamente:

* Si no tiene credenciales guardadas, levanta su propio punto de acceso abierto **`LEDuCub`** con portal cautivo DNS.
* Si configuras el Wi-Fi de casa desde el propio móvil, se conecta a tu red y queda accesible directamente en **`http://leducub.local`** (mDNS).
* Desde el navegador del teléfono puedes encender/apagar, ajustar el brillo seguro (`5` a `140` para no freír la fuente de 5V), cambiar velocidad, activar la rotación automática y saltar entre los 9 efectos 3D — guardando todo en la memoria NVS del ESP32 para que recuerde tu último ajuste al reiniciar.

![](/images/2026-12-23-leducubesp32-03-webapp-movil.webp)

### Antes vs. Después en vídeo

Aquí tenéis el contraste directo en vídeo: del montaje de febrero de 2025 y los efectos sueltos de la v1 al motor 3D actual a 50 FPS:

<video controls playsinline preload="metadata" style="width:100%;max-width:360px;display:block;margin:1.5rem auto;border-radius:1rem;">
  <source src="/videos/2026-12-23-leducubesp32-demo.mp4" type="video/mp4" />
</video>

### Todo el código y los modelos 3D en abierto

Es increíble cómo un proyecto hardware que llevabas meses teniendo en la estantería cobra una segunda vida completa en una tarde cuando replanteas el software desde cero con ayuda de la IA.

Ahh!!! Todo —el firmware v2 modular en PlatformIO, el diagnóstico de orientación, los fuentes en **FreeCAD** y los ficheros `.3mf` listos para imprimir— sigue publicado en dominio público (licencia CC0) en [el repositorio de GitHub LEDuCubESP32](https://github.com/akirasan/LEDuCubESP32 "repositorio LEDuCubESP32 en GitHub") por si alguien se anima a montarse el suyo o añadirle más efectos 3D ;)
