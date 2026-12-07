# Revisión — Desactivación reversible de Caja, Clientes y Cuenta Corriente

Commit revisado: `4ee02bb` (feat: ocultar Caja, Clientes y Cuenta Corriente de forma reversible).
Base: `839eeed`. 9 archivos, todos **Modified** (0 agregados, 0 borrados).

## Evidencia de build (criterio 1)
El mensaje de commit registra: `dotnet build SistemaAlmacen.slnx => Compilacion correcta, 0 Errores`.
Evidencia presente y suficiente; no se re-ejecutó la suite. No hubo duda concreta que justificara spot-check:
el único punto dudoso (local `montoEfectivo` asignado y no leído en `ConfirmVentaAsync`) no es error en C#
sin warnings-as-errors, y el build correcto registrado lo confirma.

## Verificación por criterio

### 1. Build pasa
OK. Evidencia en el commit (ver arriba).

### 2. Reversibilidad (comentado, no borrado, con nota de reactivación)
OK. Todos los bloques desactivados usan `@* *@` (Razor) o `/* */` // (C#) y llevan comentario `REACTIVAR ...`:
- NavMenu: nav-items Caja y Clientes envueltos en `@* *@` con nota REACTIVAR.
- CajaPage, HistorialCierres, Clientes, ClienteForm (ambas `@page`), CuentaCorriente: `@page` comentada con nota.
- VentaService: bloques de caja envueltos en `/* */` con nota REACTIVAR.
- MedioPagoService: filtro con comentario REACTIVAR CUENTA CORRIENTE.
Además el `plan.md` incluye pasos exactos de reactivación por funcionalidad.

### 3. Nada borrado / sin migraciones ni cambios de esquema
OK. `git show --name-status`: los 9 archivos son `M`. No hay archivos agregados ni eliminados, ni migraciones
nuevas. El seed del medio Cuenta Corriente (Id 5) y la columna `EsCuentaCorriente` no se tocan; la exclusión es
por filtro en la capa de servicio, no en BD.
Nota (no bloqueante): en `NuevaVenta.razor` se eliminó la pequeña tarjeta "Cliente: Consumidor Final", pero ese
elemento se había añadido en el commit previo `839eeed` (no es funcionalidad original) y la Cliente Section
original completa permanece comentada y reactivable. No constituye borrado de funcionalidad original.

### 4. Lógica de ventas correcta
OK.
- `ConfirmVentaAsync`: el bloque `CAJA_NO_ABIERTA` está comentado con `/* */` → se permite efectivo sin caja.
  El bloque `RegistrarVentaEfectivoAsync` (post-SaveChanges) también comentado. `montoEfectivo` sigue calculado
  pero no leído: local asignado-no-leído, válido en C# (no rompe build; confirmado por build correcto registrado).
- Transacción intacta: `RollbackTransactionAsync` / `CommitTransactionAsync` / `SaveChangesAsync` siguen en su
  lugar; los `catch` de concurrencia y genérico conservan el rollback.
- Camino de cuenta corriente inerte: con el medio CC excluido, `montoCuentaCorriente` siempre 0 en ventas nuevas,
  por lo que los `if (montoCuentaCorriente > 0)` no se ejecutan. Código conservado, documentado con NOTA.
- `AnularVentaAsync`: declaración de `montoEfectivo` eliminada y sus usos quedan dentro del bloque comentado
  `/* */`; no hay referencia a variable no declarada en código vivo. El cálculo dentro del foreach quedó
  comentado línea a línea; sólo persiste el acumulado de `montoCuentaCorriente`. Compila y la reversión de
  cuenta corriente queda inerte pero correcta para datos históricos.
- `ClienteId`: `ConfirmarVenta` envía `ClienteId = (int?)null`; el backend acepta null (asocia cliente solo si
  `request.ClienteId is not null`; la exigencia de cliente solo aplica si `montoCuentaCorriente > 0`, inalcanzable).

### 5. Medio CC excluido de forma reversible / navegación / NuevaVenta sin cliente
OK.
- UI: `CargarMediosPago()` conserva `.Where(m => !m.EsCuentaCorriente)`.
- Backend: `MedioPagoService.GetActivosAsync` filtra `!EsCuentaCorriente`. El endpoint `GET api/medios-pago`
  (`[HttpGet]` → `GetActivos`) que consume la venta usa esa ruta; el ABM admin usa `api/medios-pago/all`
  (`GetAll`, sin filtrar), por lo que el admin sigue viendo todos los medios. Ni registro ni columna borrados.
- Navegación: nav-items Caja y Clientes ocultos; rutas `@page` de CajaPage, HistorialCierres, Clientes,
  ClienteForm (ambas) y CuentaCorriente comentadas. Resto de módulos intactos (Nueva Venta, Historial,
  Dashboard, Usuarios, Categorias, Productos, Proveedores, Compras, Medios de Pago, Facturacion, Reportes,
  Auditoria, Inicio).
- `NuevaVenta.razor` no exige cliente (Cliente Section comentada; envío con `ClienteId` null).

## Observación adicional (no bloqueante)
`NuevaVenta.razor` incorpora una función nueva de "efectivo recibido / vuelto" (cálculo de cambio) con helpers
`PagoSoloEfectivo`, `Vuelto`, `EfectivoInsuficiente`, `OnMedioPagoChanged`, `HandleEfectivoKeyDown`. Es aditiva,
acotada a la venta en efectivo y coherente con "vender en efectivo"; no afecta ningún criterio ni borra nada.
No se solicita cambio.

## Veredicto
Sin hallazgos bloqueantes. Todos los criterios de aceptación se cumplen de forma reversible y sin tocar BD.
APPROVED.
