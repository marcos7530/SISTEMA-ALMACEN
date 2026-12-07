# Plan de implementación — Desactivar (ocultar) Caja, Clientes y Cuenta Corriente de forma reversible

## Contexto y decisiones de diseño

Objetivo: ocultar/desactivar de forma **reversible** (comentar, no borrar) cinco funcionalidades en el POS
Blazor WASM + ASP.NET Core, sin tocar base de datos, entidades ni migraciones.

Hallazgos de la exploración (confirmados leyendo el código):

1. **La UI de "Nueva Venta" YA está en el estado final deseado.** En
   `src/SistemaAlmacen.Client/Pages/Ventas/NuevaVenta.razor` (commit `839eeed` + cambio sin commitear):
   - La "Cliente Section" está comentada con `@* ... *@`; la venta se envía siempre con `ClienteId = (int?)null`.
   - `CargarMediosPago()` ya filtra `.Where(m => !m.EsCuentaCorriente)`, por lo que el medio "Cuenta Corriente"
     NO aparece en la pantalla de cobro.
   - `RequiereCliente` y los métodos de selección de cliente están comentados.
   => **Los puntos D (lado UI) y E del pedido ya están resueltos.** El plan solo verifica que siga así; no
   re-hace ese trabajo. Decisión: no volver a tocar la UI de venta salvo que la verificación revele un dangling.

2. **El medio "Cuenta Corriente" (Id 5, `EsCuentaCorriente = true`) se siembra vía migración EF** (`HasData`,
   visto en `ApplicationDbContextModelSnapshot.cs` y los `.Designer.cs`). No se toca: el pedido prohíbe migraciones/BD.
   Decisión de diseño para el punto D: **no desactivar el medio en BD**; en su lugar se excluye por
   `EsCuentaCorriente == true` en la capa que lo entrega. La UI ya lo hace. Se **añade además** un filtro
   defensivo en el backend (`MedioPagoService.GetActivosAsync`) para que ningún consumidor del endpoint
   `GET /api/medios-pago` reciba el medio CC, cerrando el camino también si otra UI lo consumiera. Reversible
   por comentario. Es la opción preferida del pedido (filtrar en la capa que entrega los medios).

3. **La verificación de caja y los movimientos de caja viven en** `VentaService.cs`
   (`ConfirmVentaAsync` y `AnularVentaAsync`). Hay que desactivarlos para vender en efectivo sin caja.
   - Al desactivar el reverso de caja en la anulación, la variable `montoEfectivo` queda sin uso en ese método.
     Decisión: conservar el cálculo de `montoEfectivo`/`montoCuentaCorriente` pero comentar solo el bloque que
     usa `_cajaService`, y silenciar el "no usado" con un `_ = montoEfectivo;` dentro del comentario de
     reactivación **no** — mejor: dejar el cálculo comentado también y así no quedan variables muertas. Ver paso 6.
   - Los bloques de cuenta corriente en `VentaService` quedan **inertes** por diseño: con el medio CC excluido,
     `montoCuentaCorriente` siempre es 0 y esos `if (montoCuentaCorriente > 0)` nunca entran. No se borran ni
     comentan (son código correcto que simplemente no se ejecuta). Se documenta esto con un comentario.

4. **Patrón de desactivación reversible** (ya usado en `CuentaCorriente.razor` y `NuevaVenta.razor`):
   envolver el bloque en `@* ... *@` (Razor) o `/* ... */` // comentarios de línea (C#), y dejar SIEMPRE un
   comentario `REACTIVAR:` explicando cómo volver a habilitarlo.

Comando de build/verificación del proyecto (de README.md):
`dotnet build SistemaAlmacen.slnx` (debe terminar en `Build succeeded`, 0 errores).
Tests: `dotnet test SistemaAlmacen.slnx`.

Estructura razor de rutas: comentar `@page "..."` con `@* *@` quita el registro de ruta del componente sin
borrar el componente. Para `ClienteForm.razor`, que tiene DOS `@page` (uno con parámetro `{Id:int}`), se
comentan AMBAS líneas juntas; el bloque `@code` con `[Parameter] int Id` permanece y compila (un parámetro
sin ruta asociada es válido en Blazor). Decisión: comentar `@page` es la alternativa reversible menos invasiva
y suficiente para que las páginas no sean navegables por URL.

---

# Implementation Plan

- [ ] 1. Ocultar los ítems de navegación "Caja" y "Clientes" en el menú lateral.
      En `src/SistemaAlmacen.Client/Layout/NavMenu.razor`, envolver en `@* ... *@` el `<div class="nav-item">`
      del enlace `href="caja"` (bloque "Caja", dentro de `<AuthorizeView><Authorized>`) y el `<div class="nav-item">`
      del enlace `href="clientes"` (bloque "Clientes", dentro de `<AuthorizeView Roles="Administrador">`).
      Dejar inmediatamente antes de cada bloque comentado una nota:
      `@* REACTIVAR CAJA: descomentar este nav-item para volver a mostrar "Caja". Desactivado temporalmente. *@`
      y la equivalente para Clientes. NO tocar los demás nav-item (Nueva Venta, Historial, Dashboard, Usuarios,
      Categorias, Productos, Proveedores, Compras, Medios de Pago, Facturacion, Reportes, Auditoria, Inicio).
      Files: src/SistemaAlmacen.Client/Layout/NavMenu.razor
      Verify: `dotnet build SistemaAlmacen.slnx` termina en `Build succeeded` con 0 errores.

- [ ] 2. Deshabilitar la ruta navegable de la página de Caja.
      En `src/SistemaAlmacen.Client/Pages/Caja/CajaPage.razor`, comentar la directiva de ruta:
      `@* @page "/caja" *@` y agregar encima
      `@* REACTIVAR CAJA: descomentar la línea @page "/caja" para volver a exponer la pantalla. Página y lógica conservadas. *@`
      Dejar el resto del componente intacto.
      Files: src/SistemaAlmacen.Client/Pages/Caja/CajaPage.razor
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded`. (Opcional runtime: navegar a `/caja` ya no resuelve.)

- [ ] 3. Deshabilitar la ruta navegable del historial de cierres de caja.
      En `src/SistemaAlmacen.Client/Pages/Caja/HistorialCierres.razor`, comentar
      `@* @page "/caja/historial-cierres" *@` y agregar la nota
      `@* REACTIVAR CAJA: descomentar la línea @page "/caja/historial-cierres". Página y lógica conservadas. *@`
      Files: src/SistemaAlmacen.Client/Pages/Caja/HistorialCierres.razor
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded`.

- [ ] 4. Deshabilitar la ruta navegable del listado de Clientes.
      En `src/SistemaAlmacen.Client/Pages/Clientes/Clientes.razor`, comentar `@* @page "/clientes" *@` y
      agregar `@* REACTIVAR CLIENTES: descomentar la línea @page "/clientes". Página y lógica conservadas. *@`
      Files: src/SistemaAlmacen.Client/Pages/Clientes/Clientes.razor
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded`.

- [ ] 5. Deshabilitar las rutas navegables del formulario de Clientes (crear/editar).
      En `src/SistemaAlmacen.Client/Pages/Clientes/ClienteForm.razor`, comentar AMBAS directivas de ruta
      juntas: `@* @page "/clientes/crear" *@` y `@* @page "/clientes/editar/{Id:int}" *@`, con la nota
      `@* REACTIVAR CLIENTES: descomentar ambas líneas @page para volver a exponer crear/editar. El parámetro [Parameter] int Id del bloque @code se conserva. *@`
      El bloque `@code` (incluido `[Parameter] int Id`) permanece sin cambios.
      Files: src/SistemaAlmacen.Client/Pages/Clientes/ClienteForm.razor
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded` (confirmar que el parámetro de ruta huérfano no rompe compilación).

- [ ] 6. Alinear la página de Cuenta Corriente al mismo patrón (ruta deshabilitada).
      En `src/SistemaAlmacen.Client/Pages/Clientes/CuentaCorriente.razor` ya existe el comentario de que la UI
      no tiene punto de entrada. Para alinear con Caja/Clientes y evitar acceso directo por URL, comentar
      `@* @page "/clientes/{ClienteId:int}/cuenta-corriente" *@` y ajustar la nota de cabecera existente
      añadiendo: `REACTIVAR CUENTA CORRIENTE: descomentar la línea @page para volver a exponer la pantalla.`
      El bloque `@code` (incluido `[Parameter] int ClienteId`) y toda la lógica permanecen.
      Files: src/SistemaAlmacen.Client/Pages/Clientes/CuentaCorriente.razor
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded`.

- [ ] 7. Permitir venta en efectivo SIN caja abierta: desactivar la verificación CAJA_NO_ABIERTA.
      En `src/SistemaAlmacen.Business/Services/VentaService.cs`, método `ConfirmVentaAsync`, comentar el bloque
      completo `if (montoEfectivo > 0) { var hayCajaAbierta = await _cajaService.HayCajaAbiertaAsync(1); if (!hayCajaAbierta) { rollback; return Failure(..., "CAJA_NO_ABIERTA"); } }`
      con `/* ... */` y dejar encima el comentario:
      `// REACTIVAR CAJA: descomentar este bloque para volver a exigir caja abierta en pagos en efectivo.`
      No cambiar firmas ni el resto de la validación de pagos.
      Files: src/SistemaAlmacen.Business/Services/VentaService.cs
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded`; luego `dotnet test SistemaAlmacen.slnx`.
      Nota: si algún test existente afirma el error `CAJA_NO_ABIERTA`, ajustarlo en el paso 10 (no fallar el build).

- [ ] 8. Desactivar el registro de ingreso de caja al confirmar la venta.
      En `ConfirmVentaAsync` (mismo archivo), comentar con `/* ... */` el bloque
      `if (montoEfectivo > 0) { var cajaResult = await _cajaService.RegistrarVentaEfectivoAsync(montoEfectivo, venta.UsuarioId, 1); if (!cajaResult.IsSuccess) { _logger.LogWarning(...); } }`
      que viene DESPUÉS de `SaveChangesAsync`. Nota encima:
      `// REACTIVAR CAJA: descomentar para volver a registrar el ingreso de caja por ventas en efectivo.`
      `montoEfectivo` sigue usándose en el paso 7 (ahora comentado) — para evitar warning de variable sin uso,
      conservar su cálculo (no genera warning en C# porque se asigna; un local asignado y no leído no rompe el build).
      Si el compilador emitiera advertencia tratada como error, dejar `_ = montoEfectivo;` con comentario de reactivación.
      Files: src/SistemaAlmacen.Business/Services/VentaService.cs
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded`.

- [ ] 9. Desactivar el reverso de caja en la anulación, sin romper la transacción ni dejar variables muertas.
      En `AnularVentaAsync` (mismo archivo), comentar con `/* ... */` el bloque
      `if (montoEfectivo > 0) { var reversoCaja = await _cajaService.RevertirVentaEfectivoAsync(...); if (!reversoCaja.IsSuccess) { rollback; return Failure(...); } }`.
      Como `montoEfectivo` quedaría calculado pero sin leer, comentar TAMBIÉN el cálculo de `montoEfectivo`
      dentro del `foreach` de `venta.Pagos` (la línea `montoEfectivo += pago.Monto;` y su `if (mp.EsSistema)`),
      dejando solo el camino de `montoCuentaCorriente`. Alternativamente, conservar el foreach completo y añadir
      `_ = montoEfectivo;`. Elegir la opción que compile sin warnings-as-errors. Nota encima de cada bloque:
      `// REACTIVAR CAJA: descomentar para volver a revertir el ingreso de caja al anular una venta en efectivo.`
      El bloque de `montoCuentaCorriente` (reverso de cuenta corriente) se CONSERVA tal cual: queda inerte porque
      ninguna venta nueva tendrá pagos CC, pero sigue siendo correcto para datos sembrados/históricos.
      Dejar comentario: `// NOTA: con el medio Cuenta Corriente oculto, montoCuentaCorriente es 0 en ventas nuevas; este bloque queda inerte salvo datos históricos.`
      Files: src/SistemaAlmacen.Business/Services/VentaService.cs
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded`; `dotnet test SistemaAlmacen.slnx`.

- [ ] 10. Añadir filtro defensivo en el backend para excluir el medio "Cuenta Corriente".
      En `src/SistemaAlmacen.Business/Services/MedioPagoService.cs`, método `GetActivosAsync`, filtrar los
      medios con `EsCuentaCorriente == true` antes de mapear:
      `.Where(mp => !mp.EsCuentaCorriente)` sobre el resultado de `_unitOfWork.MediosPago.GetActivosAsync()`.
      Dejar comentario: `// REACTIVAR CUENTA CORRIENTE: quitar este filtro .Where(!EsCuentaCorriente) para volver a ofrecer el medio "Cuenta Corriente" en la venta. Se filtra aquí (no en BD) para no tocar el seed de migración.`
      NO cambiar `GetAllAsync` (lo usa el ABM de Medios de Pago del admin, que debe seguir viéndolos todos).
      Confirmar que `MedioPagoDto` expone `EsCuentaCorriente` (ya lo hace en `MapToDto`).
      Files: src/SistemaAlmacen.Business/Services/MedioPagoService.cs
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded`; `dotnet test SistemaAlmacen.slnx`.

- [ ] 11. Verificar que la UI de Nueva Venta sigue correcta (NO re-hacer, solo confirmar).
      Leer `src/SistemaAlmacen.Client/Pages/Ventas/NuevaVenta.razor` y confirmar: (a) la "Cliente Section" sigue
      comentada; (b) `CargarMediosPago()` conserva `.Where(m => !m.EsCuentaCorriente)`; (c) `ConfirmarVenta`
      envía `ClienteId = (int?)null`. Si todo está, no cambiar nada. Si falta algo, aplicar el mismo patrón
      reversible con nota `REACTIVAR`.
      Files: (solo lectura, salvo corrección puntual) src/SistemaAlmacen.Client/Pages/Ventas/NuevaVenta.razor
      Verify: `dotnet build SistemaAlmacen.slnx` → `Build succeeded`.

- [ ] 12. Verificación integral final.
      Ejecutar `dotnet build SistemaAlmacen.slnx` (0 errores) y `dotnet test SistemaAlmacen.slnx`. Si algún test
      afirmaba el comportamiento viejo de caja (p. ej. espera `CAJA_NO_ABIERTA` al vender en efectivo sin caja),
      actualizar ese test para reflejar el nuevo comportamiento (venta permitida), dejando claro en el nombre/
      comentario que es por la desactivación temporal de caja. No borrar tests de caja no relacionados.
      Files: tests afectados bajo tests/SistemaAlmacen.Business.Tests (si los hubiera)
      Verify: `dotnet test SistemaAlmacen.slnx` → todos los tests en verde.

---

## PASOS EXACTOS DE REACTIVACIÓN (por funcionalidad)

### 1) Apertura y Cierre de Caja
- `src/SistemaAlmacen.Client/Layout/NavMenu.razor`: descomentar el `<div class="nav-item">` con `href="caja"`.
- `src/SistemaAlmacen.Client/Pages/Caja/CajaPage.razor`: descomentar `@page "/caja"`.
- `src/SistemaAlmacen.Client/Pages/Caja/HistorialCierres.razor`: descomentar `@page "/caja/historial-cierres"`.
- `src/SistemaAlmacen.Business/Services/VentaService.cs` → `ConfirmVentaAsync`: descomentar el bloque de
  verificación `CAJA_NO_ABIERTA` (paso 7) y el bloque de `RegistrarVentaEfectivoAsync` (paso 8).
- `src/SistemaAlmacen.Business/Services/VentaService.cs` → `AnularVentaAsync`: descomentar el cálculo de
  `montoEfectivo` y el bloque `RevertirVentaEfectivoAsync` (paso 9).

### 2) Gestión de Clientes
- `src/SistemaAlmacen.Client/Layout/NavMenu.razor`: descomentar el `<div class="nav-item">` con `href="clientes"`.
- `src/SistemaAlmacen.Client/Pages/Clientes/Clientes.razor`: descomentar `@page "/clientes"`.
- `src/SistemaAlmacen.Client/Pages/Clientes/ClienteForm.razor`: descomentar `@page "/clientes/crear"` y
  `@page "/clientes/editar/{Id:int}"`.

### 3) Cuenta Corriente (fiado)
- `src/SistemaAlmacen.Client/Pages/Clientes/CuentaCorriente.razor`: descomentar
  `@page "/clientes/{ClienteId:int}/cuenta-corriente"`.
- (Opcional, para re-exponer el acceso desde la lista de clientes: ver el botón "Cta. Cte." comentado en
  `Clientes.razor`/filtro `_soloCuentaCorriente`, ya comentado desde antes.)

### 4) Vender en efectivo sin caja abierta  (ya habilitado por la desactivación de caja)
- Para VOLVER a exigir caja abierta: revertir el paso 7 (descomentar el bloque `CAJA_NO_ABIERTA` en
  `ConfirmVentaAsync` de `VentaService.cs`). Esto está ligado a la reactivación de Caja (punto 1).

### 5) Medio de pago "Cuenta Corriente"
- `src/SistemaAlmacen.Business/Services/MedioPagoService.cs` → `GetActivosAsync`: quitar el filtro
  `.Where(mp => !mp.EsCuentaCorriente)`.
- `src/SistemaAlmacen.Client/Pages/Ventas/NuevaVenta.razor`:
  - En `CargarMediosPago()`: quitar `.Where(m => !m.EsCuentaCorriente)`.
  - Descomentar la "Cliente Section" del markup, los campos/métodos de cliente en `@code`
    (`_busquedaCliente`, `_clientesDisponibles`, `_clienteSeleccionado`, `BuscarClientes`, `SeleccionarCliente`,
    `QuitarCliente`, `RequiereCliente`), y en `ConfirmarVenta` enviar el `ClienteId` seleccionado en lugar de `null`.

> Nota: El registro en BD del medio "Cuenta Corriente" (Id 5, `EsCuentaCorriente = true`) y todas las entidades,
> DTOs, controladores, servicios y migraciones de Caja/Clientes/Cuenta Corriente permanecen intactos. Reactivar
> es solo descomentar; no requiere migraciones ni cambios de esquema.

## Gaps / supuestos
- Se asume que comentar `@page` es suficiente para "no navegable" (es el enfoque recomendado por el pedido).
  Las páginas siguen existiendo como componentes; nadie las enlaza, por lo que no son alcanzables por UI ni URL.
- No se desactivan los endpoints de API de Caja/Clientes/CuentaCorriente (el pedido pide ocultar del sistema de
  uso, no bloquear la API). Si se quisiera bloquear también la API, sería un paso adicional reversible (comentar
  rutas de controllers), pero NO está en el alcance confirmado y podría romper el seed/tests; se deja fuera.
- Si `dotnet test` revela tests que fijan el comportamiento viejo de caja, el paso 12 los alinea.
