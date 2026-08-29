# ACTIVELEX 2.0 · SAIYAN EDITION

**ELITE PRO · MODO DIOS · iPhone First · PWA Ready · GitHub Pages Ready**

Identidad visual inspirada en entrenamiento Saiyajin con el slogan: **“Entrena tu mente como Goku, domina tu idioma como un Saiyajin.”** La app conserva la lógica educativa real de ACTIVELEX: Active Recall, repetición espaciada, listening, speaking, shadowing, errores, favoritos, progreso independiente por idioma y biblioteca editable.

> Nota: el personaje es una referencia visual inspirada en Goku/Dragon Ball. Para una publicación comercial conviene sustituirlo por una mascota original para evitar problemas de propiedad intelectual.

ACTIVELEX 2.0 es una PWA multidioma diseñada para iPhone que combina **Active Recall, repetición espaciada, listening, speaking, shadowing y producción activa**. No necesita backend para funcionar y guarda el progreso localmente.

## Idiomas incluidos

- **English (US):** 500 palabras frecuentes + 100 phrasal verbs.
- **Français:** 500 entradas esenciales entre vocabulario y frases prácticas.
- **中文 · Mandarin:** 500 entradas con caracteres, pinyin, significado en español y frases prácticas.

Cada idioma conserva progreso, favoritos, contenido personal y resultados de estudio.

## ACTIVELEX 2.0 incluye

- Pantalla `Hoy` simplificada: selector de idioma, hero, sesión inteligente, Para hoy, Racha, Precisión y Meta diaria.
- Encabezado dinámico: `ENGLISH BY OMAR A A A`, `FRANÇAIS BY OMAR A A A` o `中文 BY OMAR A A A`.
- Centro de Estudio con Sesión inteligente, Daily Challenge, Vocabulario, Frases, Listening Recall, Speaking, Shadowing, Español → idioma, Gramática activa, Mis errores, Favoritos e Inmersión.
- Biblioteca totalmente editable.
- El formulario **nunca guarda por cerrar o cancelar**. Solo `Guardar` modifica la biblioteca. Si hay cambios sin guardar, ACTIVELEX pregunta antes de descartarlos.
- Pronunciación por voz del navegador con selector de velocidad 0.65×–1.10×.
- Speaking Lab con porcentaje aproximado basado en reconocimiento de voz y similitud textual. **No es una evaluación fonética profesional**.
- Animaciones de Correcto / Casi / Incorrecto.
- Repetición espaciada local, dominio por elemento, errores y favoritos.
- Modo Inmersión de 4 niveles.
- Exportación/importación JSON.
- Sin cuentas, analytics ni trackers.
- PWA offline después de la primera carga correcta.

## Diseño fijo para iPhone

El `body` no hace scroll. ACTIVELEX usa una carcasa `100dvh`:

- Encabezado anclado arriba.
- Tab bar anclada completamente a `bottom: 0`.
- Safe areas mediante `env(safe-area-inset-*)`.
- Cada sección usa su propio panel interno desplazable solo cuando es necesario.

Está optimizada para el área CSS del **iPhone 11 Pro Max (414 × 896)** y también responde a otros tamaños y orientación horizontal.

## Archivos

```
ACTIVELEX_2_0/
├── index.html
├── styles.css
├── app.js
├── data.js
├── manifest.webmanifest
├── sw.js
├── README.md
└── assets/icons/
```

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo `ACTIVELEX`.
2. Abre el repositorio → **Add file → Upload files**.
3. Sube **el contenido de esta carpeta**, de forma que `index.html` quede en la raíz.
4. Pulsa **Commit changes**.
5. Ve a **Settings → Pages**.
6. En `Build and deployment`, selecciona **Deploy from a branch**.
7. Branch: `main`. Folder: `/(root)`.
8. Guarda y espera a que GitHub publique el sitio.

Las rutas son relativas y compatibles con `usuario.github.io/NOMBRE-REPOSITORIO/`.

## Instalar en iPhone

1. Abre la URL publicada desde **Safari**.
2. Compartir → **Añadir a pantalla de inicio**.
3. Pulsa **Añadir**.
4. Abre ACTIVELEX desde el icono.

Para que el Service Worker pueda guardar los recursos offline, abre la aplicación al menos una vez con internet después de publicar una nueva versión.

## Privacidad y respaldo

Los datos se guardan en `localStorage`. No se envían a un servidor. Usa **Ajustes → Exportar respaldo** periódicamente, especialmente antes de borrar datos de Safari, cambiar de dispositivo o modificar el sitio.

## Nota sobre Speaking

Safari/iOS decide la disponibilidad del reconocimiento de voz. El porcentaje de ACTIVELEX compara el texto reconocido con la frase objetivo; por tanto es una aproximación práctica de producción oral, no un análisis exacto de fonemas, stress ni entonación.

## ACTIVELEX 2.0 Home Launcher

Esta edición usa una pantalla principal tipo app con personaje masculino vectorial integrado, botones de acceso en forma de iconos, microanimaciones, selector de idioma y acceso directo a la sesión inteligente. La navegación principal ya no depende de una barra inferior: cada icono abre su módulo y las pantallas secundarias muestran un botón fijo para volver al inicio.

El diseño está optimizado especialmente para iPhone 11 Pro Max (414 × 896 CSS px), respetando `safe-area-inset-*`, notch y Home Indicator. En pantallas más pequeñas el contenido usa desplazamiento interno sin mover el encabezado de la app.


## Referencias visuales incluidas
- `assets/images/activelex-goku-reference.png`
- `assets/images/activelex-2-reference-board.png`

Estas imágenes sirven como referencia del lenguaje visual; la interfaz funcional se construye con HTML, CSS y JavaScript.


## Icono de iPhone / PWA
Esta edición incluye un icono Saiyan/Goku dedicado para la pantalla de inicio de iPhone. Se generan versiones de 180×180, 192×192, 512×512 y 1024×1024. Si iOS conserva el icono anterior después de actualizar GitHub Pages, elimina ACTIVELEX de la pantalla de inicio, abre la web nuevamente en Safari y usa **Compartir → Añadir a pantalla de inicio**.
