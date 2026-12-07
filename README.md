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

1. Toca **☰ Acordes** para abrir el panel. Al entrar está oculto y todo cerrado: abre solo lo que quieras. Tiene dos modos:
   - **Por forma:** raíz en 6ª, 5ª o 4ª cuerda → grupo (Básicos, Sus, Séptimas, Sextas y novenas, Jazz) → acorde.
   - **Por escala:** elige la nota y la escala o modo, y verás sus 7 acordes en triada y en séptima.
   - **Pentatónica:** las 5 cajas de la pentatónica menor o mayor en cualquier nota, con la forma de acorde móvil que encierra cada una.
2. Con **◀ ▶** (o deslizando el dedo sobre el diagrama) pasas al siguiente acorde. En **Por escala** avanzan al siguiente grado de la escala.
3. Con **−** y **+** eliges en qué traste va la raíz; la app muestra el nombre del acorde. Los botones **Rasgueo** y **Arpegio** lo hacen sonar.
4. **✕ Ocultar** esconde el panel para ver el acorde en pantalla completa.
5. **📖** abre una guía opcional (cómo leer el diagrama, por qué la forma se puede mover por el mástil, cómo nombrar el acorde, escalas y modos, y qué significa cada tipo). **?** muestra cómo instalarla. Ninguna de las dos se abre sola, salvo la de instalación la primera vez.

### Pentatónica

La escala pentatónica (menor: 1 ♭3 4 5 ♭7, mayor: 1 2 3 5 6) se toca en **5 cajas** que cubren todo el mástil. Las notas del acorde (raíz, 3ª y 5ª) están dentro de la escala, así que **cada caja encierra una de las 5 formas móviles de acorde** (C, A, G, E y D, el sistema CAGED). La app dibuja la caja y resalta esa forma: punto naranja = raíz, puntos oscuros = notas del acorde, círculos vacíos = resto de la escala. **🔊 Acorde** toca la forma y **🎶 Escala** toca la caja de grave a agudo. Todo se repite 12 trastes más arriba. Las formas C y G solo aparecen en esta vista; E, A y D son las mismas de los demás modos.

### Por escala

Escalas y modos incluidos: Mayor (Jónico), Dórico, Frigio, Lidio, Mixolidio, Menor natural (Eólico), Locrio, Menor armónica y Menor melódica, en las 12 notas. Cada grado muestra su triada y su séptima, con el traste ya calculado. **Cuerda de la raíz** decide en qué forma se dibuja (en *Auto* usa la más cercana al inicio del mástil).

### Cómo leer el diagrama

- Las cuerdas van de la **6ª (izquierda)** a la **1ª (derecha)**.
- La **R** marca el traste de la raíz. Muévete a cualquier traste y la forma sigue valiendo.
- El punto naranja es la nota raíz, que da el nombre al acorde.
- ✕ = cuerda que no se toca.
- Los números bajo el diagrama son los trastes relativos a la raíz (`0` = traste de la raíz, `-1` = uno antes).

## Acordes incluidos (47 formas)

| Raíz | Acordes |
|---|---|
| 6ª cuerda (forma E) | Mayor, menor, dim, 7, m7, maj7, m7b5, m(maj7), maj7#5, 6, m6, 9, sus4, 5, 7 jazz, m7 jazz, maj7 jazz |
| 5ª cuerda (forma A) | Mayor, menor, dim, aug, 7, m7, maj7, m7b5, dim7, m(maj7), maj7#5, 6, m6, 9, 7#9, sus2, sus4, 5 |
| 4ª cuerda (forma D) | Mayor, menor, dim, aug, 7, m7, maj7, m7b5, dim7, m(maj7), maj7#5, sus4 |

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
