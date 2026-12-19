---
layout: ../../layouts/post.astro
title: "Danjiki: mi app Android open source para ayuno intermitente (sin anuncios ni internet)"
pubDate: 2026-12-19
description: "Cómo he montado Danjiki (断食), una app Android en Kotlin y Jetpack Compose para llevar el ayuno intermitente en local, sin cuentas, sin publicidad y bajo licencia MIT."
author: "akirasan"
isPinned: false
excerpt: "Cómo he montado Danjiki (断食), una app Android en Kotlin y Jetpack Compose para llevar el ayuno intermitente en local, sin cuentas, sin publicidad y bajo licencia MIT."
image:
  src: "/images/2026-12-19-danjiki-app-ayuno-portada.webp"
  alt: "Danjiki, app Android open source de ayuno intermitente en Kotlin y Jetpack Compose"
tags: ["Android", "Kotlin", "Jetpack Compose", "OpenSource", "DIY", "maker"]
---

Cómo he montado Danjiki (断食), una app Android en Kotlin y Jetpack Compose para llevar el ayuno intermitente en local, sin cuentas, sin publicidad y bajo licencia MIT.

Si alguna vez has buscado una aplicación de ayuno intermitente en Google Play ya sabes el panorama que hay: la mitad te obligan a crear una cuenta antes de poder pulsar un simple botón de "Empezar", casi todas te meten muros de pago cada dos pantallas para enseñarte una triste gráfica y, de propina, van cargadas de rastreadores para algo que en el fondo es... un temporizador con un historial.

Como esto de pagar suscripciones mensuales por un cronómetro me daba bastante pereza, decidí montarme mi propia app en Android Studio con **Kotlin y Jetpack Compose** y liberarla como proyecto open source bajo licencia MIT. Se llama **Danjiki (断食)** —que en japonés significa literalmente «ayuno»— y vamos al lío a ver qué lleva por dentro!!!

![](/images/2026-12-19-danjiki-app-ayuno-portada.webp)

### Temporizador limpio y cuatro estilos de anillo

La pantalla principal va directa al grano: arriba tienes los objetivos rápidos más habituales (`12:12`, `14:10`, `16:8`, `18:6`, `20:4`, `24h`, `36h` y `48h`) junto a un selector personalizado por si te da por ajustar horas a medida.

En el centro está el anillo circular de progreso en tiempo real, con acceso directo para retocar la hora de inicio si se te olvidó darle al botón al terminar de cenar (típico despiste mío) y una nota opcional al cerrar el ayuno.

Aquí me entretuve un poco más de la cuenta con la parte visual y acabé metiendo **cuatro estilos de anillo distintos** dibujados en `Canvas`: **Trazado Zen**, **Trama ASCII** (puntos con degradado por densidad), **Halo punteado** y **Filamento doble**. Además puedes elegir si el color del círculo cambia solo según la fase metabólica, sigue el tema de la app o usa un color fijo personalizado.

![](/images/2026-12-19-danjiki-app-ayuno-01.webp)

### Fases metabólicas en directo (y 100 % editables)

Justo debajo del temporizador aparece la tarjeta del ciclo actual y la línea temporal completa de fases metabólicas. Por defecto vienen configuradas 6 etapas clásicas:

* **0 h · Digestión y absorción:** subida inicial de glucosa e insulina.
* **4 h · Descenso de insulina:** uso del glucógeno hepático.
* **12 h · Quema de grasas:** transición metabólica.
* **16 h · Cetosis metabólica:** producción activa de cetonas.
* **24 h · Autofagia celular:** reciclaje y limpieza celular.
* **48 h · Renovación profunda:** para ayunos prolongados.

Lo bueno es que no van grabadas a fuego: desde los ajustes puedes editar horas, textos y colores, añadir fases nuevas o restaurar las predeterminadas cuando quieras.

![](/images/2026-12-19-danjiki-app-ayuno-02.webp)

### Estadísticas, gráfica semanal y copia en JSON

En la pestaña de **Historial y estadísticas** he querido mantener todo visual y sin ruido:

* **Cuatro tarjetas resumen:** ayunos registrados con metas cumplidas, duración promedio y total acumulado, récord personal y racha de días seguidos.
* **Gráfica de progreso semanal:** compara de un vistazo las horas de ayuno y comida de cada día frente a tu línea de meta.
* **Historial agrupado por año y mes:** con posibilidad de añadir registros manuales, editar notas o borrar entradas.
* **Importar y exportar en JSON:** tus datos son tuyos. Puedes sacar una copia completa en un fichero `.json` estándar y volver a importarla en otro móvil con detección automática de duplicados.

![](/images/2026-12-19-danjiki-app-ayuno-03.webp)

### Personalización, notificaciones locales y widget

La app incluye tema **Claro, Oscuro o Sistema**, seis paletas de color (incluido **Material You** dinámico en Android) y **notificaciones locales** para avisarte al cumplir el objetivo o al entrar en una nueva fase metabólica, reprogramadas automáticamente tras reiniciar el teléfono mediante un `BootReceiver`.

También trae un **widget adaptable para la pantalla de inicio** con tres diseños responsivos (*Compact*, *Standard* y *Expanded*) que muestra el cronómetro en marcha y la fase actual sin tener que abrir la app.

![](/images/2026-12-19-danjiki-app-ayuno-04.webp)

### Privacidad de verdad: cero permiso de `INTERNET`

Una de las reglas que me marqué desde el minuto uno era que la app no necesitara conectarse a ningún servidor. Todo vive en una base de datos **SQLite local (`danjiki.db`)** y en `SharedPreferences`.

De hecho, si echas un vistazo al `AndroidManifest.xml`, los únicos permisos que declara son estos dos:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
```

Ni permiso de `INTERNET`, ni analíticas, ni SDKs de terceros. Compila limpio con Kotlin 2.2, Jetpack Compose y Material 3 (`minSdk 33`).

### Demo rápida en vídeo

<video controls playsinline preload="metadata" style="width:100%;max-width:360px;display:block;margin:1.5rem auto;border-radius:1rem;">
  <source src="/videos/2026-12-19-danjiki-demo.mp4" type="video/mp4" />
</video>

### Código abierto (MIT) y descarga directa del APK

El proyecto ya está publicado en abierto bajo licencia **MIT** por si quieres compilarlo en Android Studio, curiosear cómo están montados los anillos en Compose o el widget responsivo, o adaptarlo a tu gusto.

Y si prefieres probarla directamente sin abrir Android Studio, también he dejado subida la **APK compilada y optimizada (3,7 MB, Android 13+)** en la sección de *Releases*:

* **Código fuente en GitHub:** [github.com/akirasan/Danjiki](https://github.com/akirasan/Danjiki "repositorio Danjiki en GitHub")
* **Descargar APK lista para instalar (v1.0.0):** [github.com/akirasan/Danjiki/releases/latest](https://github.com/akirasan/Danjiki/releases/latest "descargar APK Danjiki v1.0.0")

Ahh!!! Si la pruebas o te animas a cacharrear con el código, ya me contarás qué te parece ;)
