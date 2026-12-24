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
| Las tiendas, sus logos y fotos | De la página web del centro comercial (diciembre 2026). Son 52 tiendas. |
| El plano del piso 1 | Del **plano real** del centro comercial (2010–2011): muros, locales, escaleras, ascensores, baños y jardineras. |
| Las tiendas del piso 1 | Están en su **local real**, según el número que publica la página web. Son 23 y ocupan todos los locales. Studio F y Studio F Men comparten el L1-20: la división entre las dos es aproximada. |
| El plano del piso 2 | **Provisional**: es un plano de ejemplo (`Mall.dwg`) hasta tener el real. |
| Las tiendas del piso 2 | Son las otras 29 (pisos 2 y 3, sótano y una isla del piso 1). Su lugar en el mapa es de ejemplo; el piso y el local de la ficha sí son los reales. |
| Bancas, matas y postes del piso 2 | Son de decoración. |

La ficha de cada tienda muestra los datos que la tienda publica en la página web (horario, teléfono, Instagram). No muestra correos ni nombres de encargados.

---

## Antes de publicarlo para todo el público

1. **Cambiar el plano del piso 2** por el real, y confirmar que el plano del piso 1 sigue vigente.
2. **Pedir permiso a las tiendas** para mostrar sus logos.

Si es solo para mostrarlo en una reunión o usarlo dentro del centro comercial, no hace falta.

---

<sub>Créditos técnicos: el 3D usa Three.js (licencia MIT, en `libs/three`) y la letra Nunito (licencia OFL, en `fonts`).</sub>
