# Manual de Usuario — Sistema POS (Punto de Venta)

> Guía práctica para el uso diario del sistema.
> Dirigida a usuarios **Administradores** y **Vendedores**.

---

## Índice

1. [Introducción](#1-introducción)
2. [Roles y permisos](#2-roles-y-permisos)
3. [Primeros pasos: ingresar al sistema](#3-primeros-pasos-ingresar-al-sistema)
4. [Recuperar la contraseña](#4-recuperar-la-contraseña)
5. [Pantalla principal (menú)](#5-pantalla-principal-menú)
6. [Categorías](#6-categorías)
7. [Productos y stock](#7-productos-y-stock)
8. [Registrar una venta](#8-registrar-una-venta)
9. [Historial de ventas y anulaciones](#9-historial-de-ventas-y-anulaciones)
10. [Medios de pago](#10-medios-de-pago)
11. [Facturación electrónica (ARCA/AFIP)](#11-facturación-electrónica-arcaafip)
12. [Reportes](#12-reportes)
13. [Dashboard](#13-dashboard)
14. [Usuarios](#14-usuarios)
15. [Auditoría](#15-auditoría)
16. [Preguntas frecuentes](#16-preguntas-frecuentes)

---

## 1. Introducción

El **Sistema POS** es una aplicación para gestionar un comercio de forma integral. Con él podés:

- Administrar **productos, categorías y stock**.
- Registrar **ventas** con uno o varios medios de pago (pago mixto).
- **Anular ventas** (solo Administrador) reponiendo el stock automáticamente.
- Emitir **facturación electrónica** (ARCA/AFIP) con PDF y envío por email.
- Ver **reportes y gráficos** del negocio.
- Consultar la **auditoría** de todas las operaciones.

La aplicación funciona desde el navegador y puede instalarse como una app (PWA). No necesitás instalar nada adicional para usarla: solo abrir la dirección que te indicó el administrador (por ejemplo `https://localhost:5001`).

---

## 2. Roles y permisos

El sistema tiene dos tipos de usuario. Lo que podés hacer depende de tu rol:

| Módulo | Administrador | Vendedor |
|--------|:-------------:|:--------:|
| Iniciar sesión / recuperar contraseña | ✅ | ✅ |
| Ver productos, categorías y stock | ✅ | ✅ (solo lectura) |
| Crear/editar productos y categorías | ✅ | ❌ |
| Registrar ventas | ✅ | ✅ |
| Anular ventas | ✅ | ❌ |
| Medios de pago | ✅ | ❌ |
| Facturación ARCA/AFIP | ✅ | ❌ |
| Reportes y dashboard | ✅ | ❌ |
| Usuarios | ✅ | ❌ |
| Auditoría | ✅ | ❌ |

> **En resumen:** el **Vendedor** se enfoca en vender y consultar; el **Administrador** gestiona todo el sistema.

---

## 3. Primeros pasos: ingresar al sistema

1. Abrí el navegador en la dirección del sistema.
2. Ingresá tu **email** y tu **contraseña**.
3. Hacé clic en **Iniciar sesión**.

![Pantalla de login](carpeta-tfi/img/capturas/01-login.jpeg)

**Credenciales del administrador inicial (primera vez):**

| Campo | Valor |
|-------|-------|
| Email | `admin@sistema.local` |
| Contraseña | `Admin123!` |

> **Importante:** por seguridad, cambiá la contraseña del administrador después del primer ingreso.

### Bloqueo por intentos fallidos

Si ingresás la contraseña incorrecta varias veces seguidas, la cuenta se **bloquea temporalmente** (15 minutos) para protegerla. Esperá ese tiempo o pedile al administrador que te ayude.

---

## 4. Recuperar la contraseña

Si olvidaste tu contraseña:

1. En la pantalla de login, hacé clic en **¿Olvidaste tu contraseña?**
2. Ingresá tu email y confirmá.
3. Vas a recibir un **correo** con un enlace para crear una contraseña nueva.
4. Abrí el enlace, escribí la nueva contraseña y guardá.

![Recuperar contraseña](carpeta-tfi/img/capturas/03-recuperar-contrasena.png)

Al abrir el enlace del correo, escribí tu nueva contraseña, confirmala y guardá:

![Crear nueva contraseña](carpeta-tfi/img/capturas/23-nueva-contrasena.png)

> Por seguridad, el sistema **no revela** si un email existe o no. Si el email está registrado, recibirás el correo.

---

## 5. Pantalla principal (menú)

Una vez dentro, verás el **menú de navegación** con los módulos disponibles según tu rol. Desde ahí accedés a productos, ventas, reportes, etc.

![Menú del administrador](carpeta-tfi/img/capturas/02-menu-admin.png)

---

## 6. Categorías

Las categorías agrupan los productos (por ejemplo: Bebidas, Limpieza, Golosinas) y definen un **margen de ganancia**.

**Para administradores:**

1. Entrá a **Categorías** desde el menú.
2. Para crear una, hacé clic en **Nueva categoría**, completá el nombre y el margen, y guardá.
3. Para editar o desactivar, usá los botones de cada fila.

![Categorías](carpeta-tfi/img/capturas/13-categorias.png)

Formulario de alta/edición de categoría (nombre y margen de ganancia):

![Formulario de categoría](carpeta-tfi/img/capturas/25-categoria-form.png)

> Los vendedores pueden **ver** las categorías, pero no modificarlas.

---

## 7. Productos y stock

El módulo de **Productos** permite gestionar el inventario.

### Ver y buscar productos

Entrá a **Productos** desde el menú. Podés buscar por nombre o filtrar. El sistema marca en color los productos con **stock bajo** para que sepas qué reponer.

![Productos con stock bajo](carpeta-tfi/img/capturas/09-productos-stock-bajo.png)

### Crear o editar un producto (administrador)

1. Hacé clic en **Nuevo producto**.
2. Completá los datos: nombre, categoría, precio, stock inicial, código de barras, etc.
3. Guardá.

![Formulario de producto](carpeta-tfi/img/capturas/10-producto-form.png)

### Reponer stock por escaneo de código de barras

Para sumar unidades a un producto:

1. Entrá a la opción de **reposición**.
2. Escaneá el **código de barras** del producto (o escribilo).
3. Indicá la cantidad a ingresar y confirmá. El stock se actualiza al instante.

![Reponer por escaneo](carpeta-tfi/img/capturas/11-reponer-escaneo.png)

### Dar de baja stock (merma, rotura, vencimiento)

Cuando necesitás descontar stock por un motivo que no es una venta:

1. Entrá a la opción de **baja de stock**.
2. Elegí el producto, la cantidad y el **motivo** de la baja.
3. Confirmá. Queda registrado en el historial de movimientos.

![Baja de stock](carpeta-tfi/img/capturas/12-baja-stock.png)

---

## 8. Registrar una venta

Este es el flujo central del día a día. Lo pueden hacer tanto vendedores como administradores.

### Paso 1 — Buscar productos y armar el carrito

1. Entrá a **Nueva venta**.
2. Buscá los productos por **nombre** o por **código de barras** y agregalos.
3. Ajustá las cantidades. El sistema **valida el stock** disponible: no te deja vender más de lo que hay.

![Nueva venta — búsqueda](carpeta-tfi/img/capturas/04-nueva-venta-busqueda.png)

### Paso 2 — Confirmar con el pago

Cuando el carrito está listo, pasás al cobro. Podés cobrar con **un solo medio** o combinar varios (**pago mixto**), por ejemplo parte en efectivo y parte por transferencia.

1. Elegí el/los medios de pago.
2. Ingresá los montos. La suma de los pagos debe **coincidir con el total**.
3. Confirmá la venta.

![Venta con pago mixto](carpeta-tfi/img/capturas/05-venta-pago-mixto.png)

Al confirmar, el sistema muestra el aviso de que la venta se registró correctamente:

![Venta confirmada](carpeta-tfi/img/capturas/24-venta-confirmada.png)

> Al confirmar, el sistema descuenta el stock y registra los pagos **en una sola operación**. Si algo falla, no se registra nada a medias.

---

## 9. Historial de ventas y anulaciones

### Ver el historial

Entrá a **Historial de ventas** para ver todas las ventas con su fecha, total y estado. Podés abrir el **detalle** de cualquier venta.

![Historial de ventas](carpeta-tfi/img/capturas/06-historial-ventas.png)

### Ver el detalle de una venta

Desde el detalle ves los productos vendidos, los pagos y podés acceder al **PDF del comprobante**.

![Detalle de venta](carpeta-tfi/img/capturas/07-detalle-venta.png)

### Anular una venta

Solo el **Administrador** puede anular ventas. Si una venta se registró por error:

1. Abrí la venta desde el historial.
2. Hacé clic en **Anular**.
3. Confirmá.

Al anular, el sistema **repone el stock** automáticamente y, si corresponde, emite una **nota de crédito**.

![Anular venta](carpeta-tfi/img/capturas/08-anular-venta.png)

---

## 10. Medios de pago

El administrador define las formas de pago aceptadas (efectivo, tarjetas, transferencia).

1. Entrá a **Medios de pago** desde el menú.
2. Agregá, editá o desactivá los medios según necesites.

![Medios de pago](carpeta-tfi/img/capturas/14-medios-pago.png)

> El medio **Efectivo** es del sistema y no se puede eliminar.

---

## 11. Facturación electrónica (ARCA/AFIP)

El administrador puede emitir **comprobantes electrónicos** (facturas y notas de crédito) ante ARCA/AFIP.

1. Entrá al módulo de **Facturación**.
2. Elegí la venta a facturar y emití el comprobante.
3. Si la emisión falla, el sistema permite **reintentar**.
4. El comprobante obtiene su **CAE** y un **código QR**, y se puede descargar en PDF o enviar por email.

![Facturación](carpeta-tfi/img/capturas/15-facturacion.png)

**Factura en PDF:**

![Factura PDF](carpeta-tfi/img/capturas/16-factura-pdf.png)

**Nota de crédito (al anular una venta facturada):**

![Nota de crédito](carpeta-tfi/img/capturas/17-nota-credito.png)

---

## 12. Reportes

El administrador puede generar reportes del negocio: ventas por período, productos más vendidos, inventario y stock bajo. Cada reporte se puede **exportar a PDF o Excel**.

1. Entrá a **Reportes**.
2. Elegí el tipo de reporte y el rango de fechas.
3. Generá y, si querés, exportá.

![Reportes](carpeta-tfi/img/capturas/18-reportes.png)

---

## 13. Dashboard

El **Dashboard** muestra los indicadores clave del negocio con gráficos: ventas por día, ventas por medio de pago y los productos más vendidos.

![Dashboard 1](carpeta-tfi/img/capturas/19-dashboard-1.png)

![Dashboard 2](carpeta-tfi/img/capturas/20-dashboard-2.png)

---

## 14. Usuarios

El administrador gestiona las cuentas del sistema.

1. Entrá a **Usuarios**.
2. Para crear uno, hacé clic en **Nuevo usuario**, completá nombre, email y **rol** (Administrador o Vendedor), y guardá.
3. Podés editar o desactivar usuarios existentes.

![Usuarios](carpeta-tfi/img/capturas/21-usuarios.png)

Formulario de alta/edición de usuario, con la selección de rol:

![Formulario de usuario](carpeta-tfi/img/capturas/26-usuario-form.png)

> Los usuarios no se borran físicamente: se **desactivan** para conservar el historial.

---

## 15. Auditoría

El sistema registra **automáticamente** todas las operaciones importantes (quién hizo qué y cuándo). El administrador puede consultarlas desde **Auditoría**.

![Auditoría](carpeta-tfi/img/capturas/22-auditoria.png)

> No hay que hacer nada para auditar: el registro se genera solo con cada operación.

---

## 16. Preguntas frecuentes

**No puedo ingresar, dice que la cuenta está bloqueada.**
Ingresaste mal la contraseña varias veces. Esperá 15 minutos o pedile al administrador que te ayude.

**Quiero vender un producto pero no me deja.**
Puede que no haya stock suficiente. Verificá el stock en el módulo de Productos y reponé si hace falta.

**Confirmé una venta por error, ¿cómo la deshago?**
Buscala en el Historial de ventas y usá la opción **Anular**. El stock se repone solo. Esta opción solo está disponible para el **Administrador**; si sos Vendedor, pedile que la anule.

**¿Por qué no veo los módulos de Reportes, Usuarios o Facturación?**
Esos módulos son solo para el rol **Administrador**. Si sos Vendedor, no aparecen en tu menú.

**La página no carga bien o quedó una versión vieja.**
Actualizá la página (F5). Si persiste, limpiá la caché del navegador o pedí ayuda al administrador.

**¿Puedo cobrar con efectivo y tarjeta en la misma venta?**
Sí. Al confirmar la venta, agregá los dos medios de pago e ingresá cuánto va en cada uno (pago mixto). La suma debe coincidir con el total.

---

> Este manual cubre los módulos activos de la versión actual. Algunas funciones (caja, cuenta corriente de clientes, compras a proveedores y venta sin conexión) están previstas como mejoras futuras y no se encuentran habilitadas en esta versión.
