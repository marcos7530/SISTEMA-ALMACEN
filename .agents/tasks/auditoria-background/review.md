# Revisión: Auditoría de emisión de comprobantes en background

Commit revisado: `81be6dd` — "feat: auditar emision de comprobantes en background task"

Archivos del cambio:
- `src/SistemaAlmacen.Data/Interceptors/ICurrentUserContext.cs` (nuevo)
- `src/SistemaAlmacen.Data/Interceptors/AuditoriaInterceptor.cs`
- `src/SistemaAlmacen.Server/Controllers/VentasController.cs`
- `src/SistemaAlmacen.Server/Program.cs`

## Veredicto

APPROVED — no quedan bloqueantes de corrección, seguridad ni integridad de datos alcanzables.

## Verificación del enfoque acordado

1. **Servicio scoped de usuario actual.** `ICurrentUserContext` / `CurrentUserContext`
   vive en `SistemaAlmacen.Data.Interceptors`, el mismo assembly que el interceptor, por lo
   que respeta la dirección de dependencias existente (Server → Data). Registrado como
   `AddScoped` en `Program.cs`.

2. **Captura y propagación del usuario en el controller.** En `ConfirmarVenta` el usuario
   se captura con `GetCurrentUserId()` DENTRO del request (línea ~120) y se inyecta en el
   scope del `Task.Run` con `SetUserId(...)` ANTES de `EmitirComprobanteAsync`. El mismo
   patrón se aplica en `AnularVenta` para `EmitirNotaCreditoAsync`, cubriendo los DOS
   background tasks exigidos.

3. **Ajuste del interceptor.** `ResolveUserId()` resuelve en orden: (1) HttpContext
   autenticado → usuario del claim (`NameIdentifier`/`sub`); con HttpContext pero sin
   autenticar → `SystemUserId`; (2) sin HttpContext → `ICurrentUserContext.UserId`
   inyectado; (3) sin ninguno → `null`, que corta la auditoría. Solo se omite cuando no hay
   ni HttpContext ni usuario inyectado (seeding/migraciones), preservando ese comportamiento.

## Verificación del cableado DI (punto crítico)

El `DbContext` se registra con `AddDbContext<ApplicationDbContext>((serviceProvider, options) => ... AddInterceptors(serviceProvider.GetRequiredService<AuditoriaInterceptor>()))`.
El `serviceProvider` del lambda es el proveedor scoped desde el que se resuelve el DbContext.
En el background task, `IFacturacionService` → `DbContext` se resuelven del mismo
`scope.ServiceProvider` donde el controller llamó `SetUserId`. Por tanto el interceptor y su
`ICurrentUserContext` son la MISMA instancia scoped que fijó el controller. La resolución y
el orden (SetUserId antes de SaveChanges) son correctos. Único sitio de registro del DbContext.

## Comportamientos verificados

- (a) Flujo normal con HttpContext: `ResolveUserId` devuelve el usuario del request. Preservado.
- (b) Background de comprobante / nota de crédito: HttpContext null, se usa el usuario
  inyectado por el controller → audita atribuyendo al usuario que confirmó/anuló la venta.
- (c) Seeding/migraciones: `DataSeeder.SeedAsync` crea su propio scope sin HttpContext y sin
  inyectar usuario → `ResolveUserId` devuelve null → no audita. Preservado.

## Evidencia de verificación (registrada por el coder, no re-ejecutada)

Del mensaje de commit `81be6dd`:
- `dotnet build`: 0 errores (solo advertencias NuGet/analyzers preexistentes).
- `dotnet test SistemaAlmacen.Data.Tests`: 9/9.
- `dotnet test SistemaAlmacen.Integration.Tests`: 1/1.

Ningún test construye el interceptor directamente, por lo que el nuevo parámetro del
constructor no rompe la compilación de los tests. No existe test automatizado que ejercite
la nueva lógica de resolución (los tests de integración y datos son placeholders/zona
horaria); la tarea no exigía añadir tests y la verificación de la emisión AFIP en background
requeriría integración AFIP viva. Es una brecha de cobertura, no un bloqueante.

## Nota no bloqueante (no requiere cambios)

El objetivo menciona usar `SystemUserId=1` como fallback "si no se puede capturar ese
usuario". En el código, el fallback a `SystemUserId` solo aplica cuando SÍ se inyectó un
UserId pero es ≤0. Si `GetCurrentUserId()` devolviera null, el controller no inyecta nada y
la emisión quedaría sin auditar. Sin embargo, este camino es inalcanzable en el flujo real:
`ConfirmarVenta`/`AnularVenta` están tras `[Authorize]`, y el token (`TokenService`) siempre
incluye el claim `Sub` = Id del usuario, que `GetCurrentUserId()` resuelve vía
`FindFirst("sub")`. Por tanto el usuario siempre se captura en estos endpoints y la divergencia
respecto a la redacción literal del fallback no se materializa.
