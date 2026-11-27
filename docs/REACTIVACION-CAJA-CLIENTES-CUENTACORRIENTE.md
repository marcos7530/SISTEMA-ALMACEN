# Reactivación de Caja, Clientes y Cuenta Corriente

Estas funcionalidades fueron **desactivadas temporalmente de forma reversible**. No se borró
código, entidades, DTOs, controladores ni migraciones, y **no se modificó la base de datos**.
Toda la desactivación está hecha ocultando UI, comentando rutas/lógica o filtrando listados,
siempre con un comentario `REACTIVAR ...` en el punto exacto a revertir.

Para reactivar una funcionalidad, revertí los cambios de su sección y recompilá la solución
(`dotnet build SistemaAlmacen.slnx`) con el servidor **detenido** (si la app está corriendo, las
DLLs quedan bloqueadas y además los cambios de C# no se aplican en caliente).

---

## 1. Caja (apertura y cierre)

**Menú** — `src/SistemaAlmacen.Client/Layout/NavMenu.razor`
- Descomentar el `<div class="nav-item">` del enlace "Caja" (`href="caja"`).

**Rutas / páginas**
- `src/SistemaAlmacen.Client/Pages/Caja/CajaPage.razor` → descomentar la directiva `@page "/caja"`.
- `src/SistemaAlmacen.Client/Pages/Caja/HistorialCierres.razor` → descomentar `@page "/caja/historial-cierres"`.

**Lógica de ventas** — `src/SistemaAlmacen.Business/Services/VentaService.cs`
- Descomentar la verificación de caja abierta (bloque `HayCajaAbiertaAsync` / error `CAJA_NO_ABIERTA`)
  para volver a exigir caja abierta en pagos en efectivo.
- Descomentar el registro de ingreso de caja en efectivo (`RegistrarVentaEfectivoAsync`) al confirmar venta.
- Descomentar el reverso de caja en la anulación (`RevertirVentaEfectivoAsync`).

Buscá los comentarios `REACTIVAR CAJA` en el archivo.

---

## 2. Clientes

**Menú** — `src/SistemaAlmacen.Client/Layout/NavMenu.razor`
- Descomentar el `<div class="nav-item">` del enlace "Clientes" (`href="clientes"`).

**Rutas / páginas**
- `src/SistemaAlmacen.Client/Pages/Clientes/Clientes.razor` → descomentar `@page "/clientes"`.
- `src/SistemaAlmacen.Client/Pages/Clientes/ClienteForm.razor` → descomentar `@page "/clientes/crear"` y `@page "/clientes/editar/{Id:int}"`.

**Nueva Venta** — `src/SistemaAlmacen.Client/Pages/Ventas/NuevaVenta.razor`
- Reactivar el selector de cliente (si se desea volver a asociar cliente a la venta).
  La entidad `Venta.ClienteId` sigue siendo nullable y funcional; hoy la venta se envía con `ClienteId = null`.

---

## 3. Cuenta Corriente (fiado)

**Ruta / página**
- `src/SistemaAlmacen.Client/Pages/Clientes/CuentaCorriente.razor` → descomentar
  `@page "/clientes/{ClienteId:int}/cuenta-corriente"` y el botón "Cta. Cte." en la lista de clientes.

**Medio de pago "Cuenta Corriente"** — `src/SistemaAlmacen.Business/Services/MedioPagoService.cs`
El registro del medio de pago (Id 5, `EsCuentaCorriente = true`) **sigue existiendo en la BD**;
solo se filtra en la capa de servicio. Para reactivarlo, quitá los filtros `.Where(mp => !mp.EsCuentaCorriente)`:
- En `GetActivosAsync()` → vuelve a ofrecerse como medio de cobro en la pantalla de venta.
- En `GetAllAsync(...)` → vuelve a mostrarse en la pantalla de administración de Medios de Pago.

Buscá los comentarios `REACTIVAR CUENTA CORRIENTE` en el archivo.

**Lógica de ventas** — `src/SistemaAlmacen.Business/Services/VentaService.cs`
- Los caminos de cuenta corriente (exigir cliente / `RegistrarCargoVentaAsync` / `RevertirCargoVentaAsync`)
  siguen en el código y quedan inertes porque el medio "Cuenta Corriente" ya no llega al cobro.
  Al reactivar el medio de pago (arriba), estos caminos vuelven a ejecutarse automáticamente.

---

## Notas

- No se crearon ni aplicaron migraciones. El esquema y los datos sembrados (incluido el medio
  de pago "Cuenta Corriente" Id 5) quedaron intactos.
- Medios de pago que siguen operativos en la venta: Efectivo, Tarjeta de Débito,
  Tarjeta de Crédito y Transferencia Bancaria.
- Tras cualquier reactivación, detené el servidor, recompilá y volvé a iniciarlo.
