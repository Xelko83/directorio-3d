# Directorio 3D del centro comercial

Este es un mapa en 3D del centro comercial. En él puedes:

- ver los dos pisos,
- buscar una tienda,
- filtrar por tipo de producto (ropa, comida, salud…),
- tocar un local para ver su información.

No hay que instalar nada y funciona sin internet.

---

## ¿Cómo lo abro?

**En este computador**

1. Abre la carpeta `Prototipo`.
2. Haz doble clic en `index.html`.
3. Se abre en el navegador (Chrome o Edge). Para verlo en pantalla completa, presiona **F11**.

**En una pantalla o kiosco del centro comercial**

1. Copia la carpeta `Prototipo` completa a ese computador (por ejemplo, con una memoria USB).
2. Sigue los mismos pasos de arriba.

**En internet (para abrirlo desde cualquier celular)**

Pídele a la persona que maneja la página web del centro comercial que suba la carpeta completa. Ella te dará un enlace para compartir.

Si no tienen página web, hay servicios gratuitos donde solo arrastras la carpeta y te dan un enlace. Por ejemplo, **Netlify Drop**: app.netlify.com/drop

---

## Importante

- **Copia siempre la carpeta entera.** Si solo copias `index.html`, el mapa no se ve.
- **No borres ni cambies el nombre de estas carpetas:**
  - `tiendas.js`: la lista de tiendas con sus datos.
  - `logos`: los logos de las tiendas.
  - `fotos`: las fotos de los locales.
  - `libs`: lo que dibuja el 3D.
  - `fonts`: el tipo de letra.
- `PRODUCT.md` y `DESIGN.md` son notas de diseño. No los necesitas para usar el mapa.

---

## ¿Cómo cambio las tiendas?

Lee **[COMO-EDITAR.md](COMO-EDITAR.md)**: explica cómo cambiar datos, logos y fotos, agregar o quitar tiendas, dibujar un local nuevo y subir los cambios a internet.

---

## ¿Qué es real y qué es de ejemplo?

| Parte | ¿De dónde sale? |
|---|---|
| Las tiendas, sus logos y fotos | De la página web del centro comercial (diciembre 2026). En el mapa salen 33: 23 locales, 9 burbujas y la pantalla de Directv. Oblimiel y Toscana no están en esa página: por ahora van sin logo, foto ni datos. Toscana es un punto de información de un proyecto de vivienda campestre (dato de quien conoce el sitio) y sale en Servicios. La rampa detrás de Pijamas Anita's se quitó a propósito. Exito, Banco Unión, Spring Step, Bella Piel y Velez se dibujan un poco más largos que en el plano, para tapar cuartos y espacios de servicio que parecían otros locales. |
| El plano del piso 1 | Del **plano real** del centro comercial (2010–2011): muros, locales, escaleras, ascensor, baños y el contorno de las fuentes. Las dos salidas de emergencia (junto a Alkomprar y frente a los baños) están ocultas a propósito. |
| Las tiendas del piso 1 | Están en su **local real**, según el número que publica la página web. Son 23 y ocupan todos los locales. Studio F y Studio F Men comparten el L1-20: la división entre las dos es aproximada. |
| Las burbujas y las fuentes | Las burbujas están ubicadas **a ojo**, según lo que se ve alrededor en las fotos de la página web. Directv (solo una pantalla, junto a Tigo), Oblimiel y Toscana (pegada a la izquierda de Tigo, frente a Alkomprar) se ubicaron con indicaciones de quien conoce el sitio. Los peces son decoración. |
| Las tiendas de los otros pisos | Son 28. Sus datos están guardados en `tiendas.js` con `"pisoMapa":2`, pero **no salen** en el mapa ni en la búsqueda hasta tener el plano real del piso 2. |

La ficha de cada tienda muestra los datos que la tienda publica en la página web (horario, teléfono, Instagram). No muestra correos ni nombres de encargados.

---

## Antes de publicarlo para todo el público

1. **Confirmar que el plano del piso 1 sigue vigente** (es de 2010–2011) y conseguir el de los otros pisos.
2. **Pedir permiso a las tiendas** para mostrar sus logos.

Si es solo para mostrarlo en una reunión o usarlo dentro del centro comercial, no hace falta.

---

<sub>Créditos técnicos: el 3D usa Three.js (licencia MIT, en `libs/three`) y la letra Nunito (licencia OFL, en `fonts`).</sub>
