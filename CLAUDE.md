# Chocolate · Sistema de mesas y caja

## El negocio
- **Chocolate Panadería · Café**, Patria 1301, Pueyrredón, Córdoba (Argentina).
- Dueño y encargado: **Santino Paron**. Quiere respuestas claras, cortas y que solucionen, en español rioplatense.
- Las empleadas usan el sistema en el local. Hay partes privadas solo para el dueño.
- Mismo dueño: **La Reina** (empanadas, usa Fudo) y **Buon Drinks** (bebidas alcohólicas).

## Qué es este proyecto
Un sistema de punto de venta en **un solo archivo**: `index.html` (antes se llamaba `chocolate-mesas.html`).
- **Está publicado en GitHub Pages:** https://santinoparon2021-droid.github.io/chocolate-mesas/ (repo `santinoparon2021-droid/chocolate-mesas`, rama `main`). Las compus del local lo abren desde ese link. **Para actualizar las compus alcanza con hacer push a `main`**: al abrir o recargar toman la versión nueva, y si quedó abierto se recarga solo (busca cambios cada 2 min y recarga tras 1 min sin uso, sin ventanas abiertas). Los datos no se pierden al recargar.
- `sw.js` (service worker): primero intenta bajar todo de internet y, si no hay conexión, usa la última versión guardada (modo sin internet). Solo funciona en https, no al abrir el archivo suelto.
- Los datos (localStorage) son **de cada origen**: el link y un archivo suelto tienen datos separados. Para pasar de uno al otro: Finanzas → Copia de seguridad.
- HTML + CSS + JavaScript puro, sin librerías ni servidor. Solo carga Google Fonts (si no hay internet usa fuentes del sistema).
- Se abre con **Google Chrome** en la compu del local, desde un acceso directo en el escritorio que apunta al link.
- Los datos se guardan en el **localStorage de ese Chrome** con la clave `chocolate-mesas-v1`. Los datos NO viajan con el archivo: si se abre en otra compu, arranca vacío (con los productos cargados de fábrica).

## Pantallas
Barra de arriba: **Mesas · Ventas del día · 🔒 Finanzas · 🔒 Productos**, más el botón **Caja abierta/cerrada** y la hora.

1. **Mesas** (3 columnas: mesas | productos | pedido)
   - **Mostrador** (botón grande arriba), **Salón** mesas 1 a 11 y **Afuera** A1 a A3.
   - El salón y afuera usan la lista de precios `salon`, el mostrador usa la lista `mostrador`.
   - Los productos en "Todos" van agrupados por categoría en este orden: Combos, Combos especiales, Panificaciones, Bebidas frías, Bebidas calientes. En el mostrador: Por kilo, Café para llevar, Comida, Bolsas, Bebida fría (`CAT_ORDER`).
   - **Combos** en grilla: filas = bebida base (Chico, Jarro, CCL, Chocolatada, Submarino, Cappuccino, Té) y columnas = **Solo**, +1 criollo, +2 criollos, +1 factura, +2 facturas. Se arma solo con los nombres "Base + variante". La columna **Solo** busca la bebida suelta de la misma lista: `SOLO_NAMES` (Chico → Café chico, Jarro → Café jarro, CCL → Café con leche) y, si no está ahí, el mismo nombre de la base. `addSolos()` agrega una sola vez (`settings.solos`) **Chocolatada** y **Té** en Bebidas calientes del salón, en $0 hasta que se les cargue el precio.
   - **Promos** (salón). Estuvieron ocultas (`p.hidden`, `ocultarPromos()`) hasta que Santino las aprobó: `activarPromos()` (`settings.promosActivas`) las muestra y las pasa a **Combos especiales**, con su propio color rosa (`p.color`, que pisa el de la categoría en el botón). No entran en la grilla de combos (`isMatrix` ignora los productos con `pick`). `promosLimonada()` (`settings.promosLimonada`) agrega en Combos especiales, rosa: **Limonada + Carlitos $7.500, Limonada + Mafalda $7.000, Limonada + Galletas Big $5.500** (`pick:"Limonada "`, misma `pickCostBase` que las de licuado). `ocultarGalletas()` (`settings.galletasOcultas`) oculta **Licuado + Galletas Big y Limonada + Galletas Big** hasta que lleguen las galletas. Un producto con `p.hidden` aparece en Productos con "🙈 Oculto · mostrar". Las promos son: Cerveza + Carlitos $7.500, Licuado + Carlitos $7.500, Licuado + Mafalda $7.000 y Licuado + Galletas Big $5.500 (precios actualizados una sola vez por `promoPrecios2()` / `settings.promoPrecio2`). Las agrega `addPromos()` una sola vez (`settings.promos`). Tienen el campo `pick`: al tocarlas se elige la bebida (un array de nombres para la cerveza, o un prefijo `"Licuado "` para tomar todos los licuados del salón), con el stock de cada una (las agotadas no se pueden elegir). La línea guarda `sopt` (el producto elegido) y **al cobrar descuenta el stock de esa bebida** (`pickProd`, también en `reservedOf`). Precios puestos con ~12% menos que comprar todo por separado (Carlitos tomado a $4.000 como el Tostado, Galletas Big estimadas en $1.500). `addCostos()` (`settings.costos1`) cargó una sola vez, y solo donde no había costo: licuados $1.528, Limonada menta jengibre $2.266, Mafalda $1.500 y las promos de licuado (licuado + Carlitos $2.000 / Mafalda $1.500 / Galletas Big $1.000). `addCostos2()` (`settings.costos2`) cargó las cervezas (Heineken $4.700, Brahma $1.791, Estrella Galicia $3.000) y en cada promo `pickCostBase` (lo que cuesta sin la bebida: Carlitos $2.000, Mafalda $1.500, Galletas Big $1.000). El **costo de cada línea de promo = `pickCostBase` + costo de la bebida elegida**, así Finanzas calcula bien según la cerveza o el licuado. Falta el costo de la Limonada frutos rojos. `cervezas3()` (`settings.cervezas3`): Heineken del salón a $6.500 y agrega **Stella Artois** (salón, $4.500, costo $2.875, con el mismo stock activado que las otras cervezas), también como opción de Cerveza + Carlitos. `sinHeinekenPromo()` (`settings.sinHeinekenPromo`) saca la **Heineken** de esa promo porque dejaba poca ganancia: quedan Estrella Galicia, Brahma y Stella Artois.
   - **Opciones** (▾): Café doble (Tirada en el jarro / Café con leche), Café especial (Pistachio / Caramelo / Avellana), Pastelito (Batata / Membrillo).
   - **Por kilo** (mostrador): Criollo, Pan y Pan integral. Pide los gramos y calcula el precio. "Factura (por unidad)" tiene un tope de 12.
   - **No hay comanda**: solo se imprime el **ticket al cobrar**.
   - Formas de pago al cobrar: **Efectivo**, **Transferencia** y **Cuenta corriente** (`PAY_METHODS`; Mercado Pago se sacó). Con Cuenta corriente pide **a nombre de quién** (con autocompletar de las cuentas existentes). Si el nombre no existe, crea la cuenta. Anota un movimiento "Fiado" con la mesa y los productos, y el ticket sale con "A nombre de". Gastos y movimientos siguen usando `METHODS` (sin cuenta corriente).
   - **Anular** pide el motivo: Error de registro, Falta de producto, Cambio del cliente u Otro (con comentario obligatorio).

2. **Ventas del día** (subpestañas)
   - **Arqueo de caja** (libre): se abre la caja con el monto inicial, que queda fijo. Muestra el total según el sistema (inicial + ventas + ingresos − egresos − gastos marcados para el arqueo). El conteo de cierre es por Efectivo y Transferencia y marca la diferencia en rojo o amarillo. Después se finaliza.
     - El **historial de arqueos** está bloqueado con contraseña.
   - **Gastos** (libre): fecha, nombre, importe, medio de pago y "Usar en el arqueo".
   - **🔒 Ventas**: cobros del día, más vendidos, pedidos anulados, "Copiar para la planilla", CSV y **Cerrar el día** (pasa las ventas a `archive`, que usa Finanzas).
   - **🔒 Movimientos de caja**: persona, importe, ingreso o egreso, comentario y "Usar en el arqueo".
   - **Cuentas corrientes** (libre, sin contraseña): lista con el saldo de cada persona (rojo = debe), el total que te deben y un buscador. Se puede crear una cuenta a mano. Al abrir una cuenta: **➕ Agregar deuda** (importe, detalle, quién) y **➖ Registrar pago** (importe, Efectivo/Transferencia, quién, botón "Paga todo"), más la lista de movimientos con el saldo de cada momento. Borrar un movimiento pide el motivo y lo deja tachado. Una cuenta se puede borrar solo si está al día (`closed`).
     - Datos: `state.accounts = [{id, name, created, closed?, moves:[{id, at, type:"cargo"|"pago", amount, note, by, method?, saleId?, deleted?}]}]`, saldo = `accBal`.
     - **Arqueo**: lo vendido a cuenta corriente **no entra a la caja** (se muestra aparte, informativo). Los **pagos** de cuentas sí entran, en efectivo o en transferencia según el medio (`ccp` en `shiftCalc`). En Ventas aparece la tarjeta "A cuenta corriente".
   - En gastos y movimientos, **borrar no elimina el registro**: pide un motivo y lo deja tachado en gris, con quién lo borró y cuándo. Deja de contar en los totales.

3. **🔒 Finanzas**: período (Hoy, 7 días, 30 días, Este mes, Todo), ventas, costo, ganancia, margen, gastos, resultado, ventas por día, lo más vendido, rentabilidad por producto y combos que rinden más y menos. Para la rentabilidad hace falta el **costo** de cada producto (todavía no están cargados).
   - Al final está **💾 Copia de seguridad**: "Descargar copia" baja un `.json` con todo el estado (`{app:"chocolate-mesas", savedAt, state}`) y guarda la fecha en `settings.lastBackup`. "Cargar copia" pide confirmación y reemplaza todo (`exportBackup` / `importBackup`).

   - **Colores por sector** (`CAT_COLORS` / `catColor`): Combos caramelo, Combos especiales violeta, Panificaciones y Por kilo amarillo, Bebidas calientes y Café para llevar rojo, Bebidas frías azul, Comida verde, Bolsas gris. Una categoría nueva toma un color automático. Se ve en los botones, los títulos, los filtros y la tabla de Productos.

4. **🔒 Productos**: bloqueado con la contraseña. Al entrar pide **el nombre de quien hace los cambios** (`ui.who`, se borra al bloquear). Todo cambio (precio, costo, nombre, categoría, opciones, stock, activar stock, agregar, borrar, ticket) queda en **📝 Historial de cambios** al final de la página (`state.prodLog`: `{at, by, what}`, últimos 1000). Dos listas (Salón/Afuera y Mostrador). Se puede editar nombre, categoría, se vende por (unidad o kilo), precio, costo, opciones (separadas por coma), y borrar o agregar. Abajo está la configuración del ticket: nombre, mensaje final y papel de 80 o 58 mm.
   - **📦 Stock** (arriba): en la tabla se tilda la columna **Stock** del producto, y en la tarjeta se carga cuántos hay listos (con − / +). El stock se comparte **por nombre** entre Salón y Mostrador (`state.stock[nombre en minúscula]`) y se descuenta **al cobrar**. Si no alcanza, contando lo que ya está en pedidos abiertos, no deja agregarlo. Los botones muestran "Quedan N" (en naranja con 3 o menos) o "Agotado".
   - Un producto con precio **$0** no se puede vender.
   - **Ordenar**: cada fila tiene ▲▼ (sube o baja dentro de su categoría) y ⠿ para arrastrar. Si se suelta sobre otra fila, queda antes de esa fila y toma su categoría; si se suelta sobre el título de una categoría, queda primero en esa categoría. El orden es el del array `state.products` y se ve igual en Mesas. Las categorías tienen ▲▼ y su orden se guarda en `settings.catOrder` (para las dos listas; si no está, se usa `CAT_ORDER`). La ✕ de la fila (a la izquierda, junto a ▲▼) borra el producto solo de esa lista. Columnas de la tabla: Orden·Borrar, Producto, Precio, Stock, Categoría, Se vende por, Costo, Margen, Opciones; anchos ajustados para que entre sin scroll horizontal (~1050 px).
   - **Stock compartido Salón + Mostrador**: el stock se guarda por *nombre de stock* = `p.sk || p.name` (`skey`). Si un producto de una lista cuenta stock, `syncStock()` activa también los de la otra lista con el mismo nombre de stock. En la tarjeta de Stock cada ítem tiene dos selectores (**Salón:** / **Mostrador:**) para elegir qué producto de cada lista descuenta de ese stock. Así se vinculan productos con nombres distintos (`p.sk` = nombre del stock) o se marca "— no se vende —" (si se llama igual, se le pone `sk = "solo:<id>"` para separarlo). `linkStock()` vinculó una sola vez (`settings.stockLink`) las bebidas frías de Mostrador que tienen un nombre más corto (Agua → Agua 500 ml, Powerade → Powerade 500 ml).
   - En la tarjeta de Stock los productos van agrupados por categoría (`sgrp`: Bebidas frías y Bebida fría van juntas). Cada uno tiene una **✕ que lo borra del sistema** (de Salón y Mostrador, con su stock; las ventas ya hechas no se tocan). Para dejar de contarlo sin borrarlo se destilda **Stock** en la tabla. El botón **🥤 Contar también las otras bebidas frías** activa el stock en todas las de la categoría fría (`isFria`), que arrancan en 0.
   - `addJugos()` agrega **una sola vez** (`settings.jugos`) las limonadas (menta jengibre, frutos rojos) y los licuados (banana, durazno mango, mix frutos del bosque, frutilla) en las dos listas, con stock y a **$4.000** (salón y mostrador). `settings.jugosPrecio` pasa a $4.000 los que habían quedado en $0. Si se sube `PRODUCTS_VERSION`, se vuelven a agregar.

## Contraseña
- `PIN = "2026"`. Protege: Ventas, Movimientos de caja, Finanzas, Productos (con el stock) e historial de arqueos.
- Se vuelve a bloquear con el botón "🔓 Bloquear", a los `LOCK_MIN = 10` minutos sin uso, o al recargar.
- Es una protección simple, del lado del navegador: alcanza para las empleadas, pero no es seguridad real.

## Datos (localStorage `chocolate-mesas-v1`)
`products`, `productsVersion`, `orders` (mesas abiertas), `stock`, `prodLog`, `accounts`, `sales` (cobros del día), `archive` (ventas de días cerrados), `expenses`, `moves`, `shift` (caja abierta), `arqueos`, `anulados`, `settings`.
- **Cambiar la lista de productos de fábrica**: editar `SEED_SALON` / `SEED_MOSTRADOR` y **subir `PRODUCTS_VERSION`** (hoy es 2). Al abrir, reemplaza los productos guardados sin tocar ventas, gastos ni arqueos.
- Si se agregan campos nuevos al estado, ponerlos en `fresh()`: `load()` mezcla lo guardado con esos valores por defecto.

## Impresión
- Usa `window.print()` sobre `#print-area` con el estilo del ticket (`@media print`).
- Recomendado: la impresora térmica como **predeterminada** en Windows, y el acceso directo de Chrome con `--kiosk-printing --app="https://santinoparon2021-droid.github.io/chocolate-mesas/"`, para que imprima sin preguntar.

## Cómo trabajar este archivo
- Hacer cambios chicos y puntuales, mantener todo en un solo archivo y no agregar dependencias.
- Después de editar, probar que el JS no tenga errores (por ejemplo, extraer el `<script>` y correr `node --check`).
- Para entregar una versión nueva: commit + push a `main`. Ya no hace falta reemplazar archivos en las compus.
- El repo es público: no poner datos del negocio (ventas, claves de cuentas) en el código.
- Estilo de la interfaz: barra marrón chocolate `#2e1c14`, acento caramelo `#b8692c`, letra Figtree (títulos Fraunces), todo en negrita y botones grandes para trabajar rápido.

## Pendientes / ideas
- Cargar los **costos** de los productos para que Finanzas sea real.
- Opcional: arqueo "a ciegas" (que las empleadas no vean lo que dice el sistema).

## Otros archivos
- `qr-resena.svg`: QR que abre la reseña de Google del local:
  https://search.google.com/local/writereview?placeid=ChIJ97-YCQ-YMpQRJALC3ujZiQM
  (No pedir "5 estrellas" ni dar algo a cambio de la reseña: Google lo prohíbe.)
