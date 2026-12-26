# Cómo editar el directorio por tu cuenta

Esta guía sirve para cambiar tiendas, logos, fotos y datos **sin tocar la parte del 3D**.
Casi todo se hace en un solo archivo: **`tiendas.js`**.

---

## 1. Lo que necesitas (una sola vez)

| Programa | Para qué | Dónde |
|---|---|---|
| **Visual Studio Code** (gratis) | Abrir y editar los archivos. Marca en rojo si te falta una coma. | code.visualstudio.com |
| **GitHub Desktop** (gratis) | Subir los cambios a internet y deshacer errores. | desktop.github.com |
| **Python** (ya lo tienes) | Solo para traer los datos nuevos de la página web (sección 8). | — |

En Visual Studio Code: **Archivo → Abrir carpeta…** y escoge la carpeta `Prototipo`.
A la izquierda verás todos los archivos.

---

## 2. Qué hay en la carpeta

| Archivo o carpeta | Qué es | ¿Lo editas? |
|---|---|---|
| `tiendas.js` | **La lista de tiendas**: nombre, local, logo, foto, horario, teléfono, forma en el plano… | **Sí, aquí se hace casi todo** |
| `logos/` | Los logos (imágenes `.png`). | Sí: agrega o cambia imágenes |
| `fotos/` | Las fotos de los locales (`.jpg`). | Sí: agrega o cambia imágenes |
| `index.html` | El programa: el 3D, los botones, los colores. | Solo para cambios avanzados (sección 9) |
| `libs/`, `fonts/` | El motor 3D y el tipo de letra. | **No** |
| `locales-unicentro/` | Tus Excel y los scripts que leen la página web. **No se sube a internet.** | Solo para correr los scripts |

---

## 3. Ver tus cambios

1. Guarda el archivo en Visual Studio Code (**Ctrl + S**).
2. Abre `index.html` con doble clic. Si ya está abierto, presiona **F5** en el navegador.

> **Si sale una franja roja arriba que dice "No se pudo leer tiendas.js"**, el último cambio
> dañó el archivo. Casi siempre es una **coma**, una **comilla** o un **corchete** que falta.
> Mira la sección 10.

---

## 4. Cómo es una tienda en `tiendas.js`

Cada tienda ocupa **una línea**. Esta es la de Koaj, partida en varias líneas para que se lea mejor:

```js
{"nombre":"Koaj",
 "categoria":"ropa",
 "bono":true,
 "pisoMapa":1,
 "local":"L1-24 / L1-25 / L1-26",
 "pisoReal":"Piso 1",
 "logo":"logos/28.png",
 "foto":"fotos/28.jpg",
 "horario":"Lunes a Sábados: 10:00 a.m. a 8:00 p.m. Domingos y Festivos: 11:00 a.m. a 7:00 p.m.",
 "telefono":"3216162581 / 7482847",
 "instagram":"https://www.instagram.com/modakoaj",
 "web":"https://www.koaj.co/",
 "ficha":"https://unicentrodearmenia.com/tienda/koaj/",
 "descripcion":["ropa","clothing"],
 "forma":[[42.54,31.16],[42.54,31.31],[34.62,31.31],[34.62,34.99],[22.94,34.99],[22.94,47.54],[45.19,47.54],[45.19,47.06],[46.67,47.06],[46.67,41.56],[47.17,41.56],[47.17,31.01],[46.77,31.01],[46.77,31.16]]},
```

| Campo | Qué poner |
|---|---|
| `nombre` | El nombre que se ve en el mapa y en la lista. |
| `categoria` | Una de estas, **exactamente así** (en minúscula y sin tilde): `ropa`, `calzado`, `comida`, `salud`, `belleza`, `hogar`, `tecnologia`, `regalos`, `servicios`, `entretenimiento`. Si no sabes qué vende, déjala vacía (`""`): sale en el mapa sin categoría. |
| `bono` | `true` si la tienda recibe el **Bono Regalo** del centro comercial, `false` si no. Va **sin comillas**. La ficha lo muestra en verde («Recibe el Bono Regalo») o en gris, y el botón **Reciben Bono Regalo** de la izquierda filtra solo las que sí. Si falta, cuenta como `false`. |
| `stand` | `true` si es una **burbuja** o stand en medio del pasillo: se dibuja bajita y la ficha dice «Burbuja». Si es un local normal, no hace falta ponerlo. Va **sin comillas**. |
| `alReves` (opcional) | `true` para dibujar el aviso de la burbuja en el lado contrario (por ejemplo, si está espalda con espalda con otra). Va **sin comillas**. |
| `pantalla` | `true` si es solo una **pantalla** publicitaria y no un puesto: se dibuja como un panel alto y delgado y la ficha dice «Pantalla». Va **sin comillas**. |
| `pisoMapa` | `1` para que salga en el mapa. Las que tienen `2` quedan guardadas pero **no se muestran**, hasta tener el plano real del piso 2. Va **sin comillas**. |
| `local` | El número de local, como texto. Si son varios: `"L2-48 / L2-49"`. |
| `pisoReal` | El piso que dice la ficha, por ejemplo `"Piso 2"` o `"Sótano 1"`. Si lo dejas vacío (`""`), se usa el piso del mapa. |
| `logo` | Ruta del logo, por ejemplo `"logos/koaj.png"`. Si lo dejas vacío (`""`), sale un ícono de la categoría. |
| `foto` | Ruta de la foto, por ejemplo `"fotos/koaj.jpg"`. Si la dejas vacía (`""`), la ficha sale sin foto. |
| `horario`, `telefono`, `instagram`, `web` | Texto. Separa varios teléfonos con `" / "`. Si dejas uno vacío (`""`), esa fila no aparece en la ficha. |
| `ficha` | Enlace a la página de la tienda en la web del centro comercial. Déjalo vacío (`""`) si no tiene. |
| `descripcion` | `["en español","in English"]`. Sirve para la búsqueda: si alguien escribe "zapatos" y la descripción lo dice, la tienda aparece. |
| `entradas` (opcional) | Puertas que se señalan en el mapa. Cada una lleva su punto (`x`, `z`), a qué zona llega (`lleva`) y una referencia (`junto`), en español e inglés. Mira la línea de Exito como ejemplo. |
| `palabras` (opcional) | Palabras extra para que la búsqueda encuentre esta tienda, separadas por comas. Por ejemplo: `"palabras":"corbatas, smoking",` (ponlo antes de `"forma"`). |
| `forma` | Las esquinas del local en el plano, en metros. **No la escribas a mano**: cópiala de otra tienda o dibújala con el modo editor (sección 7). |

**Reglas de escritura (las que más fallan):**

- Todo texto va entre **comillas dobles**: `"así"`. Nunca uses comillas simples ni las comillas “curvas” de Word.
- Cada línea de tienda **termina en `},`** (llave y coma).
- Si un texto lleva comillas dobles adentro, escríbelas como `\"`.
- Las rutas usan **`/`**, no `\`. Por ejemplo: `"logos/koaj.png"`.

---

## 5. Tareas comunes

### Cambiar un dato (horario, teléfono, nombre…)

1. En `tiendas.js`, presiona **Ctrl + F** y escribe el nombre de la tienda.
2. Cambia solo el texto que está **entre comillas**.
3. Guarda y recarga `index.html`.

### Cambiar el logo o la foto

1. Copia la imagen nueva en la carpeta `logos/` o `fotos/`:
   - Logo: archivo `.png`, cuadrado si se puede, de unos 256 × 256 píxeles, con fondo blanco o transparente.
   - Foto: archivo `.jpg`, horizontal, de unos 720 píxeles de ancho (así pesa poco y carga rápido).
   - El nombre del archivo va **sin espacios ni tildes**: `dolce-damore.jpg`, no `Dolce D'Amore.jpg`.
2. En la línea de la tienda, cambia `"logo":"..."` o `"foto":"..."` por la ruta nueva.

### Quitar una tienda

Borra **su línea completa**, desde `{` hasta `},`. Su espacio queda vacío en el mapa.

### Cambiar qué tiendas reciben el Bono Regalo

La lista sale de la página **Bono de regalo** de la web del centro comercial (la sección «Marcas en donde pueden redimir el bono»).
Si cambia, en la línea de cada tienda pon `"bono":true` o `"bono":false`. Las que tienen `true` también salen al buscar
«bono», «bono de regalo», «tarjeta de regalo» o «gift card».

### Mejorar la búsqueda

La búsqueda está pensada para cualquier persona, incluidos adultos mayores que no conocen los nombres de las marcas. Entiende:

- **El nombre de la tienda**, aunque se escriba sin tildes, con otras mayúsculas o en plural.
- **Palabras de todos los días.** Al buscar `zapatos` salen las tiendas de calzado; con `pastillas` o `la presión`, las droguerías;
  con `sacar plata` o `cobrar la pensión`, los bancos; con `tinto` u `onces`, las de comida.
  Estas palabras están **al final de `tiendas.js`**, en el bloque `window.PALABRAS`, con una lista por categoría. **No borres ese bloque:** sin él, buscar «zapatos» o «tenis» no da nada.
  Ahí van solo las palabras que valen para **toda** la categoría. Lo que vende una tienda en particular (como «cajero» o «nevera») va en su campo `palabras`.
  Para agregar una palabra, escríbela entre comillas y sepárala de las demás con una coma. Por ejemplo:
  `calzado: ["zapatos", "tenis", "guayos"],`
- **Frases completas.** `dónde venden zapatos` o `quiero comprar tenis` funcionan igual que `zapatos` o `tenis`:
  se ignoran las palabras de relleno ("dónde", "venden", "quiero", "comprar", "por favor"…).
  Si en la lista pones una frase de varias palabras, como `"comida para perro"`, solo cuenta cuando se escribe completa.
  Así, buscar `comida` no saca las tiendas de mascotas.
- **Errores de escritura.** Si alguien escribe `ofcors`, sale **"¿Quisiste decir Offcorss?"** y se muestran sus resultados.
  También funciona dentro de frases: `donde venden sapatos` sugiere **zapatos**.
  Esto funciona solo: usa los nombres de las tiendas y las palabras de producto, así que no hay que configurar nada.
- **Números de local, escritos de muchas formas.** Para el local L1-02 sirven `L1-02`, `l102`, `1-02`, `1 02`, `102`,
  `02 piso 1`, `local 2 del primer piso` y `piso 1 local 02`. Para los del sótano: `S1-07`, `s107` o `sótano 1 local 07`.
  `piso 2` o `sótano 1` sin número muestran todas las tiendas de ese piso. Esto sale solo del campo `local` de cada tienda:
  no hay que escribir nada más.
- **Si lo buscado está en otro piso**, el mapa cambia solo a ese piso.
- **Si no encuentra nada**, en vez de dejar la lista vacía, invita a probar con otra palabra (como "zapatos" o "droguería")
  o a tocar una categoría.

Si quieres que **una sola tienda** salga con ciertas palabras (por ejemplo, Arturo Calle al buscar `corbatas`),
agrégale el campo `palabras` en su línea (sección 4).

### Poner otra tienda en el mismo local

Es lo más común cuando una tienda cierra y llega otra:

1. Busca la línea de la tienda que se va.
2. Cambia `nombre`, `categoria`, `local`, `logo`, `foto`, `horario`, `telefono`, `instagram`, `web`, `ficha` y `descripcion`.
3. **No cambies** `pisoMapa` ni `forma`: así la tienda nueva queda en el mismo espacio del mapa.

---

## 6. Agregar una tienda nueva

1. Copia la línea completa de una tienda parecida y pégala **debajo de cualquier otra línea de tienda**, antes de la línea final `];`.
2. Cambia los datos (mira la sección 4).
3. Dibuja su forma con el modo editor (sección 7). En la línea nueva, cambia `"pisoMapa":…,"forma":[…]` por lo que copiaste.
4. Guarda y recarga.

> Ojo: si pones una tienda encima de otra, se verán montadas.

**Locales libres del piso 1.** El piso 1 es el plano real y hoy todos sus locales tienen tienda. Si quitas una, su local
sale solo, sin color y con su número. Si otra tienda llega a ese local, cambia los datos en la misma línea y deja igual
`"pisoMapa"` y `"forma"`.

---

## 7. Modo editor: dibujar dónde va un local

1. Abre `index.html`. En la barra de direcciones del navegador, agrega **`?editar`** al final
   (queda algo como `…/Prototipo/index.html?editar`) y presiona Enter.
2. El mapa abre en el **Piso 1**, que es el único por ahora.
3. Haz clic en el piso del mapa, en **cada esquina del local y en orden**, como si recorrieras el borde.
   Se va dibujando una línea roja.
   - Puedes mover y acercar el mapa entre un clic y otro: al arrastrar no se marcan puntos.
   - **Quitar último** borra la última esquina. **Borrar todo** empieza de nuevo.
   - Si cambias de piso, el dibujo empieza de cero.
4. Cuando tengas todas las esquinas, presiona **Copiar**. Se copia algo así:
   `"pisoMapa":1,"forma":[[62,8],[72,8],[72,16],[62,16]]`
5. Pégalo en la línea de la tienda, en lugar de su `"pisoMapa":…,"forma":[…]`.

Para volver al mapa normal, quita `?editar` de la dirección.

---

## 8. Actualizar con la página web del centro comercial

Esto vuelve a traer de la página web el horario, los teléfonos, Instagram, el sitio web, el local y la foto
de las tiendas que ya están en `tiendas.js`. Tarda unos 2 o 3 minutos.

Abre una terminal (en Visual Studio Code: **Terminal → Nueva terminal**) y escribe estos tres comandos, uno por uno:

```powershell
cd locales-unicentro
```

```powershell
py extraer_web.py
```

```powershell
py web_a_prototipo.py
```

- El segundo comando lee toda la página y arma el Excel `locales-unicentro/web/Locales según página web.xlsx`.
- El tercero pasa esos datos a `tiendas.js`.
- Al final te dice **qué tiendas ya no están en la página**, para que las quites o las cambies a mano.
  También te dice cuántas tiendas de la página no están en el mapa, por si quieres agregar alguna (sección 6).
- Los scripts no borran ni agregan tiendas por su cuenta: eso lo decides tú.

---

## 9. Cambios avanzados (en `index.html`)

Antes de empezar, haz una copia de `index.html`. Luego busca con **Ctrl + F** el texto de la derecha:

| Quieres cambiar… | Busca en `index.html` |
|---|---|
| Los nombres de las categorías | `const CATS=` |
| Los íconos de las categorías | `const I={` |
| Los colores de cada categoría en el mapa | `const CAT=`, y también dentro de `const THEMES=` (cada estilo tiene su propio `cat:`) |
| Los estilos del mapa (Cálido, Blanco, Negro, Azul…) | `const THEMES=` |
| Los textos de la pantalla (en español y en inglés) | `const T={` |
| Dónde está el punto "Estás aquí" | `const PINS=` (usa las mismas coordenadas que da el modo editor) |

### Cómo se hizo la búsqueda

El código de la búsqueda está en `index.html`. Para encontrarlo, busca `// ---- Búsqueda`. Funciona en cinco pasos:

1. **Se prepara cada tienda (al abrir la página).** Para cada tienda se juntan en una lista sus palabras:
   - las del nombre,
   - las de `descripcion`,
   - el nombre de su categoría,
   - las palabras **sueltas** de su categoría en `window.PALABRAS`,
   - su campo `palabras`, si lo tiene,
   - su número de local.

   Las **frases** de varias palabras de `window.PALABRAS` (como `"sacar plata"`) se guardan aparte (`s.phrases`) y solo cuentan completas.

   Todo se pasa a minúsculas y sin tildes (función `norm`), se parte en palabras (`toks`) y se le quita el
   plural (`stem`): `zapatos` → `zapato`, `relojes` → `reloj`, `celulares` → `celular`.
2. **Si lo escrito parece un número de local, se busca solo por número (`parseUnit` y `unitMatch`).**
   - Cada código del campo `local` se guarda en partes (`unitOf`): tipo (`l` local, `b` isla o módulo, `s` sótano),
     piso y número con dos cifras. Así, `L1-02` queda como tipo `l`, piso `1`, número `02`.
   - Lo escrito se lee de la misma forma. Se entienden `piso 1`, `nivel 1`, `primer`/`segundo`/`tercer piso` y `sótano`,
     y se ignoran palabras como "local", "del" o "número". Si quedan tres cifras o más, como `102`, la primera es el piso
     y el resto el número.
   - Si no dice "sótano" ni empieza por `s`, no se muestran locales del sótano.
   - Si no hay ninguna tienda con ese número, se muestra el texto de `nounit:` (en `const T={`).
3. **Se compara lo que escribe el cliente (`qMatch`).**
   - Lo escrito pasa por el mismo arreglo, y además se le quitan las palabras de relleno. La lista de relleno está en
     `const STOP=` ("dónde", "venden", "quiero", "comprar", "por favor"…). Si notas que la gente escribe otra palabra
     que estorba, agrégala ahí, separada con un espacio.
   - Si lo escrito contiene una frase de la tienda, esa frase se da por encontrada.
   - Una tienda aparece si su nombre o su local contienen lo escrito (así funciona buscar `L2-48`), **o** si
     **cada** palabra que queda coincide con una de sus palabras, o es el comienzo de una de ellas si tiene
     3 letras o más (`camis` encuentra `camisa`).
4. **Si ninguna tienda coincide, se busca qué quiso decir (`suggest`).** Prueba en este orden:
   1. **Todo lo escrito junto**, comparado con los nombres de las tiendas, las palabras de `window.PALABRAS` y las
      categorías (`closest`). Así `arturo cale` sugiere Arturo Calle.
   2. **Palabra por palabra**, sin las de relleno: cada palabra que no da resultados se cambia por la más parecida.
      Así `donde venden sapatos` sugiere zapatos.
   3. Si las palabras juntas no dan nada, **la primera palabra que sí da resultados**, primero las bien escritas.
      Así `tenis blancos baratos` sugiere tenis.

   Para medir el parecido se usa la "distancia de edición" (`dist`): cuántas letras hay que agregar, quitar,
   cambiar o voltear para pasar de una palabra a la otra. De `ofcors` a `offcorss` hay 2. Se acepta una palabra parecida
   si la distancia es como máximo un tercio de sus letras (mínimo 1). Así `ofcors` (6 letras) acepta hasta 2 errores,
   pero `xyzqw` no se parece a nada y no sugiere nada.
5. **Se muestran los resultados.**
   - El texto "¿Quisiste decir…?" sale de `dym:`, dentro de `const T={` (hay una versión en español y otra en inglés).
     Su aspecto está en el estilo `.dym`. La lista y el mapa muestran los resultados de la sugerencia, y al tocarla
     se cambia lo escrito por la palabra correcta.
   - Si no hay nada, se muestra el texto de `nothing:`, también dentro de `const T={`.

Para que sugiera **más o menos** cosas, cambia el `.34` (un tercio) de la función `closest`. Si subes el número, perdona
más errores pero puede sugerir cosas que no son. Si lo bajas, se vuelve más estricta.

**Para agregar una categoría nueva** hay que cambiar los tres primeros sitios de la tabla, usando el mismo
nombre corto en todos (por ejemplo `mascotas`). Si no estás seguro, mejor usa una de las categorías que ya hay.

**Para agregar un tercer piso o cambiar el plano** no basta con cambiar datos: cada piso viene de un dibujo de AutoCAD
(`.dwg`) que se convirtió en coordenadas (`const PF=`). El piso 1 sale del plano real del centro comercial. El piso 2
se quitó hasta tener su plano. Para agregarlo conviene pedir ayuda.

---

## 10. Si algo se daña

1. **Sale la franja roja "No se pudo leer tiendas.js":** abre `tiendas.js` en Visual Studio Code. La línea con
   el error aparece subrayada en rojo. Revisa que termine en `},` y que no falte ninguna comilla.
2. **Una tienda no aparece:** el mapa se salta las tiendas mal escritas para no romperse. Si abres
   `index.html` desde tu computador (o con `?editar`), sale una **franja café** con el nombre de cada tienda
   que no se muestra y el motivo: falta `nombre`, `pisoMapa` no es `1` ni `2`, o `forma` no tiene al menos
   3 esquinas con números. Los clientes no ven esa franja. Tócala para cerrarla.
3. **Sale un ícono en vez del logo:** la ruta de `logo` no coincide con el nombre del archivo.
   Revisa las mayúsculas, la extensión (`.png` o `.jpg`) y las tildes. El mapa pone solo el ícono de la
   categoría mientras tanto, para que no se vea una imagen rota.
4. **Instagram o sitio web escritos a medias:** puedes poner `@koaj` o `koaj.co` y el mapa arma el enlace
   completo. Los teléfonos pueden ir con o sin comillas.
5. **Quieres volver atrás:** en GitHub Desktop, haz clic derecho sobre el archivo y escoge **Discard changes**.
   El archivo vuelve a como estaba en la última versión que subiste.

---

## 11. Subir los cambios a internet

La versión pública está en **https://xelko83.github.io/directorio-3d/**. Se actualiza sola
1 o 2 minutos después de que subes los cambios.

**Con GitHub Desktop**

1. La primera vez: **File → Add local repository…** y escoge la carpeta `Prototipo`.
2. A la izquierda verás los archivos que cambiaste. Revisa que sean los que esperas.
3. Abajo a la izquierda, escribe un resumen corto (por ejemplo, "Cambia horario de Koaj") y
   presiona **Commit to main**.
4. Arriba, presiona **Push origin**.

**Con la terminal**, desde la carpeta `Prototipo`, escribe estos comandos uno por uno:

```powershell
git add -A
```

```powershell
git commit -m "Cambia horario de Koaj"
```

```powershell
git push
```

> La carpeta `locales-unicentro`, donde están tus Excel con los datos de los encargados, **nunca se sube**
> a internet: está excluida en el archivo `.gitignore`. No la saques de ahí.
