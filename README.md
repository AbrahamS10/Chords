<p align="center"><img src="icon-192.png" width="96" alt="Ícono de Acordes móviles"></p>

# Acordes móviles

Visor de **acordes móviles de guitarra** (formas sin cuerdas al aire) que puedes deslizar por todo el mástil. Pensado para el teléfono: eliges el acorde en un árbol y se ve a casi pantalla completa.

**▶ Úsala aquí:** https://abrahams10.github.io/Chords/

*English: a phone-friendly viewer of movable guitar chord shapes, installable as a PWA. Open the link above and add it to your home screen.*

## Instalar como app

No necesitas tienda de apps ni cuenta. Al abrir la página por primera vez aparece una guía; después la puedes volver a ver con el botón **?**.

| Sistema | Pasos |
|---|---|
| **iPhone** (Safari) | Compartir → **Añadir a pantalla de inicio** → Añadir |
| **Android** (Chrome) | Menú ⋮ → **Instalar app** (o *Añadir a pantalla de inicio*) |

Una vez instalada abre a pantalla completa y funciona sin internet.

## Cómo usarla

1. Toca **☰ Acordes** para abrir el árbol (al entrar está oculto y se ve el acorde en grande). Elige la **raíz**: 6ª, 5ª o 4ª cuerda.
2. Elige el grupo y el acorde (Básicos, Sus, Séptimas, Sextas y novenas, Jazz).
3. Usa **◀ ▶** o desliza el dedo sobre el diagrama para pasar al siguiente acorde.
4. Con **−** y **+** eliges en qué traste va la raíz; la app muestra el nombre del acorde. **Rasgueo** y **Arpegio** (o tocar el diagrama) lo hacen sonar.
5. **✕ Ocultar** esconde el árbol otra vez para ver el acorde en pantalla completa.
6. **📖** abre una guía opcional (cómo leer el diagrama, por qué la forma se puede mover por el mástil, cómo nombrar el acorde y qué significa cada tipo). **?** muestra cómo instalarla. Ninguna de las dos se abre sola, salvo la de instalación la primera vez.

### Cómo leer el diagrama

- Las cuerdas van de la **6ª (izquierda)** a la **1ª (derecha)**.
- La **R** marca el traste de la raíz. Muévete a cualquier traste y la forma sigue valiendo.
- El punto naranja es la nota raíz, que da el nombre al acorde.
- ✕ = cuerda que no se toca.
- Los números bajo el diagrama son los trastes relativos a la raíz (`0` = traste de la raíz, `-1` = uno antes).

## Acordes incluidos (36)

| Raíz | Acordes |
|---|---|
| 6ª cuerda (forma E) | Mayor, menor, 7, m7, maj7, 6, m6, 9, sus4, 5, 7 jazz, m7 jazz, maj7 jazz, m7b5 |
| 5ª cuerda (forma A) | Mayor, menor, 7, m7, maj7, 6, m6, sus2, sus4, 9, 7#9, m7b5, dim7, aug, 5 |
| 4ª cuerda (forma D) | Mayor, menor, 7, m7, maj7, sus4, dim7 |

Para saber qué acorde estás tocando (la app también te lo dice al elegir el traste), la nota se lee en la cuerda raíz: en la 6ª, traste 1 = F, 3 = G, 5 = A, 7 = B, 8 = C, 10 = D, 12 = E; en la 5ª, traste 2 = B, 3 = C, 5 = D, 7 = E, 8 = F, 10 = G, 12 = A.

## Usarla sin internet o en tu computadora

Es una página estática sin dependencias. Descarga el repositorio y abre `index.html` en el navegador.

## Publicar tu propia copia

1. Haz un *fork* de este repositorio (o súbelo a uno nuevo y público).
2. En **Settings → Pages** elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. Abre `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

Todas las rutas son relativas, así que funciona en cualquier nombre de repositorio.

## Personalizar

Los acordes viven en la lista `FAM` dentro de `index.html`. Cada acorde es un nombre y seis valores (de la 6ª a la 1ª cuerda):

```js
["Mayor", "0 2 2 1 0 0"]   // 0 = traste de la raíz, x = no tocar, -1 = un traste antes
```

Para agregar uno, añádelo a su familia y, si quieres, inclúyelo en un grupo de la lista `GR`. Las actualizaciones llegan solas: la app busca la versión nueva cada vez que se abre con internet y guarda una copia para usarla sin conexión.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa (HTML, CSS y JS) |
| `manifest.webmanifest` | Datos para instalarla como app |
| `sw.js` | Service worker: caché para uso sin internet |
| `icon-192.png`, `icon-512.png` | Íconos de la app |

## Licencia

[MIT](LICENSE): úsala, cámbiala y compártela libremente.
