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
  - `logos`: los logos de las tiendas.
  - `libs`: lo que dibuja el 3D.
  - `fonts`: el tipo de letra.
- `PRODUCT.md` y `DESIGN.md` son notas de diseño. No los necesitas para usar el mapa.

---

## ¿Qué es real y qué es de ejemplo?

| Parte | ¿De dónde sale? |
|---|---|
| Las tiendas y sus logos | Del listado del centro comercial (octubre 2022). Son 41 tiendas. |
| El plano de los pisos | De un plano de **ejemplo** (`Mall.dwg`). **No es el plano del centro comercial.** |
| Dónde está cada tienda | Se ubicó en el plano según su tipo de negocio. No es su local real. |
| Bancas, matas y postes | Son de decoración. |

El mapa no muestra teléfonos, correos ni nombres de encargados.

---

## Antes de publicarlo para todo el público

1. **Cambiar el plano** por el plano real del centro comercial.
2. **Pedir permiso a las tiendas** para mostrar sus logos.

Si es solo para mostrarlo en una reunión o usarlo dentro del centro comercial, no hace falta.

---

<sub>Créditos técnicos: el 3D usa Three.js (licencia MIT, en `libs/three`) y la letra Nunito (licencia OFL, en `fonts`).</sub>
