![Logo UTN FRT](img/utn-frt.png){width=3cm} ![Logo del sistema](img/logo.png){width=3cm}

# SISTEMA DE GESTIÓN PARA ALMACÉN

**Práctica Profesional Supervisada (PPS)**

| | |
|---|---|
| **Carrera** | Tecnicatura Universitaria en Programación (TUP) |
| **Institución** | Universidad Tecnológica Nacional – Facultad Regional Tucumán |
| **Autor** | Campos, Marcos Arnaldo – Leg. 49068 |
| **Tutor académico** | Ing. Raúl E. Prado |
| **Comitente / usuario** | Almacén de barrio de mi propiedad (único local) |
| **Fecha de presentación** | Noviembre 2026 (tentativa, sujeta a cambios) |
| **Versión** | 1.0 |

\newpage

## 2. ÍNDICE

1. Portada
2. Índice
3. Resumen Ejecutivo
4. Introducción
5. Estado del Arte
6. Descripción del Proyecto
7. Metodología
8. Recursos Necesarios
9. Plan de Trabajo
10. Resultados Esperados
11. Referencias
12. Anexos

\newpage

## 3. RESUMEN EJECUTIVO

### 3.1 Breve descripción del proyecto

Mi Práctica Profesional Supervisada (PPS) consiste en el diseño y desarrollo del **Sistema de Gestión para Almacén**, una aplicación web de punto de venta (POS) con arquitectura cliente–servidor. El sistema permite registrar ventas, controlar productos y stock, anular ventas (devoluciones), emitir facturación electrónica ante ARCA (ex AFIP), consultar reportes y un tablero de indicadores, y administrar usuarios con distintos permisos.

El sistema está en uso real en mi almacén, con la facturación electrónica operando con certificados y datos fiscales reales.

### 3.2 Objetivos principales

**Objetivo general:** reemplazar el registro manual en cuadernos y planillas de Excel por un sistema informático que centralice y automatice la operación diaria del almacén.

**Objetivos específicos:**

- Registrar ventas con uno o varios medios de pago y descuento automático de stock.
- Controlar el inventario con alertas de stock bajo y trazabilidad de movimientos.
- Emitir comprobantes electrónicos (facturas y notas de crédito) conforme a la normativa fiscal argentina.
- Generar reportes exportables a PDF y Excel y un tablero con gráficos.
- Controlar el acceso mediante autenticación y roles (Administrador y Vendedor).
- Mantener un registro de auditoría de las operaciones.

### 3.3 Metodología utilizada

Desarrollé el proyecto de forma individual con **Kanban** e iteraciones cortas, gestionado con un tablero en Trello y control de versiones con Git y GitHub. Descarté Scrum porque trabajé solo y esa metodología requiere un equipo con roles definidos.

### 3.4 Resultados esperados

Un sistema funcional que elimine los errores de cálculo y la pérdida de información del método manual, mantenga el stock actualizado, cumpla con la facturación electrónica y brinde reportes para la toma de decisiones.

### 3.5 Conclusiones generales

El proyecto me permitió integrar conocimientos de programación, bases de datos, arquitectura en capas y seguridad en una solución que resuelve una necesidad real de mi comercio y que hoy utilizo en producción.

\newpage

## 4. INTRODUCCIÓN

### 4.1 Contexto y antecedentes

Mi almacén es un comercio de barrio de tamaño pequeño a mediano, con un único local, que vende bebidas, perfumería, alimentos, golosinas, artículos de higiene y rubros afines. Hasta el desarrollo del sistema, registraba la operación en cuadernos y, para algunas tareas, en planillas de Excel. En el negocio trabajamos dos personas: yo como administrador y un vendedor que me reemplaza cuando no estoy.

### 4.2 Justificación

El método manual me generaba errores en las cuentas, stock desactualizado, pérdida de información y falta de reportes. A esto se suma la obligación de emitir comprobantes electrónicos, que en papel o planilla resulta lento y propenso a errores.

Desde lo académico, el proyecto me permitió integrar los contenidos de la carrera: programación orientada a objetos, modelado de bases de datos, arquitectura de software, seguridad y gestión de proyectos.

### 4.3 Objetivo general

Desarrollar e implementar un sistema de gestión que digitalice y centralice las ventas, el control de stock y la facturación del almacén, reduciendo errores y brindando información confiable.

### 4.4 Objetivos específicos

1. Registrar ventas con pago simple o mixto y descuento automático de stock.
2. Gestionar productos, categorías y stock, con alertas de stock bajo.
3. Registrar movimientos de stock (ingresos, bajas) con motivo y usuario responsable.
4. Anular ventas con reposición de stock y emisión opcional de nota de crédito.
5. Emitir facturas electrónicas ante ARCA, con reintento de las pendientes.
6. Generar reportes en PDF y Excel y un dashboard con gráficos.
7. Administrar usuarios y roles, con recuperación de contraseña por correo.
8. Registrar automáticamente una auditoría de las operaciones.

\newpage

## 5. ESTADO DEL ARTE

### 5.1 Contexto tecnológico actual

Los pequeños comercios cuentan con diversas alternativas de gestión: desde registros manuales hasta sistemas POS en la nube y ERP completos. La obligación de facturar electrónicamente en Argentina vuelve necesario que el sistema se integre con los servicios web de ARCA (ex AFIP).

### 5.2 Soluciones existentes y comparativa

Antes de desarrollar mi propia solución comparé las alternativas disponibles para un comercio como el mío:

| Alternativa | Ventajas | Limitaciones para mi caso |
|---|---|---|
| Cuaderno / Excel | Sin costo, conocido | Errores de cálculo, sin trazabilidad, sin control de acceso, sin facturación |
| POS en la nube (por ej. Loyverse, Square) | Rápidos de implantar | Pensados para otros mercados, dependencia del proveedor, personalización limitada |
| Sistemas de gestión / ERP comerciales | Funcionalidad amplia | Costo y complejidad elevados para un único local |
| **Sistema propio (esta propuesta)** | Adaptado al rubro y a la facturación argentina, código propio, sin suscripción | Mantenimiento a cargo propio |

### 5.3 Enfoques tecnológicos

- **Aplicación web de una sola página (SPA)** con Blazor WebAssembly, que ejecuta C# en el navegador.
- **API REST** con ASP.NET Core, que concentra la lógica de negocio y el acceso a datos.
- **Autenticación con JWT** (RFC 7519) y control de acceso por roles.
- **Persistencia relacional** con SQL Server y Entity Framework Core.

### 5.4 Fundamentación del aporte

Mi proyecto aporta una solución completa, a medida del rubro, que combina gestión de ventas y stock con facturación electrónica real, en una arquitectura en capas mantenible y con registro de auditoría.

\newpage

## 6. DESCRIPCIÓN DEL PROYECTO

### 6.1 Problemática detectada

- Errores en las cuentas por cálculo manual.
- Stock desactualizado y sin trazabilidad.
- Pérdida de información en cuadernos.
- Falta de reportes para decidir compras y precios.
- Dificultad para emitir comprobantes fiscales.

### 6.2 Solución propuesta

Desarrollé un sistema web con los siguientes módulos:

| Módulo | Descripción | Rol |
|---|---|---|
| Autenticación | Inicio de sesión, cierre de sesión, recuperación de contraseña por correo, bloqueo temporal tras intentos fallidos | Todos |
| Usuarios | Alta, edición, estado activo/inactivo y rol | Administrador |
| Categorías | Alta, edición, estado y margen de ganancia por categoría | Administrador |
| Productos y stock | Alta y edición, código de barras, precio de costo y margen, stock mínimo, alerta de stock bajo, reposición por escaneo, baja de stock por motivo | Administrador (edita); Vendedor (consulta) |
| Ventas | Búsqueda por nombre o código de barras, carrito, pago simple o mixto, historial y detalle | Vendedor y Administrador |
| Anulación de ventas (devoluciones) | Anulación con motivo, reposición de stock y emisión opcional de nota de crédito | Administrador |
| Medios de pago | Administración de medios de pago activos | Administrador |
| Facturación electrónica | Emisión de factura ante ARCA, reintento de pendientes, PDF del comprobante, envío por correo, nota de crédito | Administrador |
| Reportes | Ventas por período, productos más vendidos, inventario y stock bajo, con exportación a PDF y Excel | Administrador |
| Dashboard | Indicadores y gráficos (ventas por día, medios de pago, productos más vendidos) | Administrador |
| Auditoría | Registro automático de operaciones (fecha, usuario, operación, entidad) | Administrador |

![Pantalla de inicio de sesión](img/capturas/01-login.jpeg)

![Menú principal y panel de control con el rol Administrador](img/capturas/02-menu-admin.png)

### 6.3 Alcance y limitaciones

**Incluye:** los módulos de la tabla anterior.

**No incluye en esta versión (mejoras futuras):**

- Control de caja (apertura, cierre y arqueo).
- Registro de compras y gestión de proveedores.
- Gestión de clientes y cuenta corriente.
- Operación sin conexión (la base técnica existe, pero no está habilitada en las pantallas).
- Aplicación móvil nativa y gestión de múltiples sucursales.

**Limitaciones:** las ventas se registran a nombre de *Consumidor Final*; el sistema requiere un servidor con SQL Server y conexión a Internet para la facturación electrónica.

### 6.4 Roles y permisos

| Funcionalidad | Administrador | Vendedor |
|---|---|---|
| Registrar ventas y ver historial | Sí | Sí |
| Consultar productos | Sí | Sí |
| Alta y edición de productos, categorías, medios de pago | Sí | No |
| Anular ventas | Sí | No |
| Facturación, reportes, dashboard, auditoría, usuarios | Sí | No |

### 6.5 Historias de usuario

**HU1 – Registrar una venta.** Como vendedor, quiero buscar productos por nombre o código de barras, armar el carrito y cobrar con uno o más medios de pago, para registrar la venta y descontar stock automáticamente.
*Criterios:* valida stock; la suma de pagos debe igualar el total; descuenta stock al confirmar.

**HU2 – Gestionar productos.** Como administrador, quiero crear y editar productos con costo, margen, categoría, stock y stock mínimo, para mantener el catálogo actualizado.
*Criterios:* el precio de venta se calcula con el margen; los productos se inactivan, no se borran.

**HU3 – Controlar el stock.** Como administrador, quiero ver los productos con stock bajo o agotado, reponer stock por escaneo y dar de baja por motivo, para mantener el inventario real.
*Criterios:* alerta visual de stock bajo; la baja exige motivo (rotura, vencimiento, pérdida, robo, error de carga u otro).

**HU4 – Anular una venta.** Como administrador, quiero anular una venta indicando el motivo, para corregir errores o gestionar devoluciones.
*Criterios:* repone el stock; permite emitir nota de crédito; la venta queda registrada como anulada.

**HU5 – Facturar electrónicamente.** Como administrador, quiero emitir la factura de una venta ante ARCA y reintentar las pendientes, para cumplir con la obligación fiscal.
*Criterios:* obtiene el CAE; si ARCA no responde, la venta queda pendiente de facturación; se puede descargar el PDF y enviarlo por correo.

**HU6 – Consultar reportes.** Como administrador, quiero ver y exportar reportes por período a PDF o Excel, para analizar el negocio.

**HU7 – Gestionar usuarios.** Como administrador, quiero crear usuarios con rol y activarlos o inactivarlos, para controlar los accesos.

**HU8 – Recuperar contraseña.** Como usuario, quiero recuperar mi contraseña por correo electrónico, para volver a ingresar al sistema.

### 6.6 Reglas de negocio

| Código | Regla |
|---|---|
| RN1 | No se puede vender un producto sin stock suficiente (se considera lo ya cargado en el carrito). |
| RN2 | La cantidad por ítem debe estar entre 1 y 10.000. |
| RN3 | Solo se pueden agregar o quitar productos de una venta en estado Borrador. |
| RN4 | Una venta debe tener al menos un producto y al menos un medio de pago. |
| RN5 | El monto de cada pago debe ser mayor a cero y la suma de pagos debe coincidir con el total. |
| RN6 | Una venta puede pagarse con más de un medio de pago (pago mixto). |
| RN7 | Al confirmar una venta se descuenta el stock dentro de una transacción; si algo falla, no se modifica ningún dato. |
| RN8 | Solo se pueden anular ventas confirmadas y es obligatorio indicar el motivo; la anulación repone el stock. |
| RN9 | Una venta tiene como máximo una factura; la nota de crédito requiere una factura emitida y no puede duplicarse. |
| RN10 | Si ARCA no está disponible, la venta queda en estado Pendiente de facturación y puede reintentarse. |
| RN11 | Un producto con stock menor o igual a su stock mínimo se marca como stock bajo. |
| RN12 | Productos, categorías, usuarios y medios de pago se inactivan en lugar de eliminarse. |
| RN13 | Solo el Administrador gestiona usuarios, anula ventas, factura y accede a reportes y auditoría. |
| RN14 | Tras varios intentos fallidos de inicio de sesión, la cuenta se bloquea 15 minutos. |
| RN15 | La sesión (token JWT) expira a los 30 minutos. |

### 6.7 Requisitos específicos

**Requisitos funcionales**

| Código | Descripción | Prioridad |
|---|---|---|
| RF01 | Registrar, modificar e inactivar productos y categorías. | Alta |
| RF02 | Registrar ventas con búsqueda por nombre o código de barras. | Alta |
| RF03 | Admitir pago mixto con varios medios de pago. | Alta |
| RF04 | Descontar stock al vender y reponerlo al anular. | Alta |
| RF05 | Alertar productos con stock bajo o agotado. | Alta |
| RF06 | Reponer stock por escaneo y dar de baja por motivo. | Media |
| RF07 | Emitir facturas y notas de crédito electrónicas, con PDF y envío por correo. | Alta |
| RF08 | Reintentar facturas pendientes de forma individual o masiva. | Media |
| RF09 | Generar reportes de ventas, productos más vendidos, inventario y stock bajo. | Alta |
| RF10 | Exportar reportes a PDF y Excel. | Media |
| RF11 | Mostrar un dashboard con indicadores y gráficos. | Media |
| RF12 | Gestionar usuarios, roles y estado. | Alta |
| RF13 | Recuperar contraseña por correo. | Media |
| RF14 | Registrar auditoría automática de operaciones. | Media |

**Requisitos no funcionales**

| Código | Descripción |
|---|---|
| RNF01 | Autenticación con JWT y contraseñas almacenadas con hash BCrypt. |
| RNF02 | Autorización por roles (Administrador y Vendedor). |
| RNF03 | Base de datos relacional (SQL Server) con integridad referencial y transacciones. |
| RNF04 | Interfaz web responsiva, utilizable desde el navegador. |
| RNF05 | Aplicación instalable como PWA. |
| RNF06 | Fechas y horas mostradas en horario de Argentina. |
| RNF07 | Arquitectura en capas con separación de responsabilidades. |

### 6.8 Matriz de trazabilidad

| Historia de usuario | Reglas de negocio | Requisitos funcionales |
|---|---|---|
| HU1 Registrar venta | RN1–RN7 | RF02, RF03, RF04 |
| HU2 Gestionar productos | RN12 | RF01 |
| HU3 Controlar stock | RN11 | RF05, RF06 |
| HU4 Anular venta | RN8, RN9 | RF04, RF07 |
| HU5 Facturar | RN9, RN10 | RF07, RF08 |
| HU6 Reportes | RN13 | RF09, RF10, RF11 |
| HU7 Usuarios | RN13 | RF12, RF14 |
| HU8 Recuperar contraseña | RN14, RN15 | RF13 |

### 6.9 Modelo de datos

Las entidades principales del alcance son: `Usuario`, `TokenRecuperacion`, `Categoria`, `Producto`, `MovimientoStock`, `Venta`, `DetalleVenta`, `VentaPago`, `MedioPago`, `Comprobante` y `AuditoriaLog`.

Relaciones destacadas:

- `Venta` 1–N `DetalleVenta` y `Venta` 1–N `VentaPago` (permite pago mixto).
- `Producto` N–1 `Categoria`.
- `Venta` 1–N `Comprobante` (factura y nota de crédito).
- `Producto` 1–N `MovimientoStock`.

El diagrama entidad-relación completo se incluye en el Anexo C.

### 6.10 Mejoras a futuro

- Control de caja con apertura, cierre y arqueo.
- Compras a proveedores.
- Clientes y cuenta corriente.
- Operación sin conexión completa.
- Aplicación móvil y múltiples sucursales.

\newpage

## 7. METODOLOGÍA

### 7.1 Enfoque metodológico

Utilicé **Kanban** con desarrollo **incremental por iteraciones**: dividí el trabajo en tarjetas de funcionalidades que avanzaban por las columnas de un tablero de Trello, e incorporé cada módulo una vez probado. Descarté Scrum porque requiere un equipo con roles definidos y desarrollé el proyecto solo.

Las fases que seguí fueron: relevamiento, diseño de arquitectura y datos, implementación por módulos, pruebas y puesta en uso, y documentación.

### 7.2 Tecnologías utilizadas

| Capa | Tecnología |
|---|---|
| Frontend | Blazor WebAssembly (.NET 10), Bootstrap, PWA, Blazor-ApexCharts |
| Backend | ASP.NET Core 10 Web API |
| Acceso a datos | Entity Framework Core 10 (Code First y migraciones) |
| Base de datos | SQL Server |
| Seguridad | JWT Bearer, BCrypt.Net |
| Reportes | QuestPDF (PDF), ClosedXML (Excel) |
| Facturación electrónica | Servicios web de ARCA mediante la librería Afip.Net; QRCoder para el QR del comprobante |
| Correo | Servicio SMTP |
| Control de versiones y gestión | Git, GitHub, Trello |

### 7.3 Arquitectura

Diseñé una arquitectura en capas, con dependencias en un único sentido:

```
Client (Blazor WASM) -> Shared
Server (API) -> Business -> Data -> Shared
```

- **Client:** interfaz de usuario.
- **Server:** controladores, autenticación y autorización.
- **Business:** servicios con las reglas de negocio.
- **Data:** entidades, repositorios y acceso a SQL Server.
- **Shared:** DTOs, enumeraciones y validadores compartidos.

### 7.4 Patrones de diseño

- **Repository y Unit of Work:** acceso a datos y transacciones (confirmar o anular una venta es atómico).
- **Inyección de dependencias:** servicios desacoplados mediante interfaces.
- **DTO:** las entidades no se exponen al cliente.
- **Result Pattern:** errores de negocio explícitos, sin depender de excepciones.
- **Interceptor de EF Core:** genera la auditoría automáticamente al guardar cambios.

### 7.5 Base de datos

Trabajé con el enfoque *Code First*: las tablas se definen como clases C# y se versionan con migraciones, que se aplican al iniciar la aplicación. Mantengo la integridad referencial y uso bajas lógicas mediante un campo de estado activo.

### 7.6 Seguridad

- Contraseñas con hash BCrypt.
- Token JWT firmado, con vencimiento a los 30 minutos.
- Autorización por roles mediante políticas.
- Bloqueo temporal de cuenta por intentos fallidos y mensajes de error genéricos.
- Configuración sensible (claves, certificados) fuera del repositorio.

### 7.7 Pruebas

Apliqué pruebas automatizadas sobre el cálculo de ventas (pruebas basadas en propiedades con FsCheck), el patrón de resultados y la conversión de zona horaria de Argentina. Las complementé con pruebas funcionales manuales de los flujos de venta, anulación, facturación y reportes, que validé en el uso real del sistema. La estructura de la solución incluye proyectos de prueba para negocio, datos e integración.

### 7.8 Gestión de versiones y colaboración

Usé Git y GitHub para el historial de cambios y Trello para el tablero Kanban. El entorno de desarrollo que utilicé fue Visual Studio Code.

\newpage

## 8. RECURSOS NECESARIOS

### 8.1 Recursos humanos

Realicé el proyecto íntegramente solo, cumpliendo los roles de analista funcional, desarrollador backend y frontend, diseñador de la base de datos, responsable de pruebas y de la documentación. Como propietario del almacén, actué además como usuario y validador de los requerimientos.

| Integrante | Legajo | Roles |
|---|---|---|
| Campos, Marcos Arnaldo | 49068 | Todos los anteriores |

### 8.2 Recursos materiales

- Computadora personal con Windows.
- .NET SDK 10 y entorno de desarrollo.
- SQL Server (LocalDB en desarrollo).
- Navegador web actualizado.
- Certificado digital y clave fiscal para el servicio de facturación electrónica de ARCA.
- Cuenta de correo con servicio SMTP.
- Conexión a Internet.

\newpage

## 9. PLAN DE TRABAJO

Comencé el desarrollo del sistema a mediados de septiembre de 2026 y lo organicé en etapas incrementales, incorporando un módulo por vez.

### 9.1 Etapas

| Etapa | Período | Actividades | Entregable | Horas estimadas |
|---|---|---|---|---|
| 1. Base del sistema | Septiembre 2026 | Estructura en capas, base de datos, autenticación, usuarios, categorías, productos, ventas, código de barras, movimientos de stock | Núcleo funcional de ventas y stock | 80 h |
| 2. Correo y facturación | Finales de septiembre 2026 | Recuperación de contraseña por correo, integración con ARCA, comprobantes, stock mínimo, dashboard | Facturación electrónica y dashboard | 45 h |
| 3. Refinamiento | Octubre 2026 | Estado activo en categorías, usuarios y medios de pago, reporte de stock bajo, corrección de zona horaria, mejoras de reportes y branding, venta a Consumidor Final | Sistema estable en uso | 40 h |
| 4. Documentación | Noviembre 2026 | Carpeta de la PPS, manual y presentación | Carpeta final | 35 h |
| **Total** | | | | **200 h** |

### 9.2 Fechas clave

- Inicio del desarrollo: mediados de septiembre de 2026.
- Facturación electrónica operativa: finales de septiembre de 2026.
- Presentación: noviembre de 2026 (tentativa).

\newpage

## 10. RESULTADOS ESPERADOS

### 10.1 Productos y logros

- Sistema web de gestión de ventas y stock en uso real.
- Facturación electrónica operativa con certificados reales.
- Reportes exportables y tablero de indicadores.
- Control de acceso por roles y auditoría de operaciones.
- Documentación técnica y de usuario.

### 10.2 Beneficios para el negocio

- Eliminación de errores de cálculo del registro manual.
- Stock actualizado y alertas de reposición.
- Información confiable para decidir precios y compras.
- Cumplimiento fiscal más ágil.

### 10.3 Impacto académico

Apliqué de manera integrada conocimientos de arquitectura de software, bases de datos, seguridad, integración con servicios externos y gestión de proyectos.

### 10.4 Impacto institucional y social

El proyecto es un ejemplo de un desarrollo de la carrera que resuelve una necesidad real de un comercio local y puede servir de referencia para futuras cohortes.

\newpage

## 11. REFERENCIAS

Anderson, D. J. (2010). *Kanban: Successful evolutionary change for your technology business*. Blue Hole Press.

Beck, K., Beedle, M., van Bennekum, A., Cockburn, A., Cunningham, W., Fowler, M., … Thomas, D. (2001). *Manifesto for Agile Software Development*. https://agilemanifesto.org

Elmasri, R., & Navathe, S. B. (2016). *Fundamentals of database systems* (7.ª ed.). Pearson.

Fielding, R. T. (2000). *Architectural styles and the design of network-based software architectures* [Tesis doctoral, University of California, Irvine].

Fowler, M. (2002). *Patterns of enterprise application architecture*. Addison-Wesley.

Jones, M., Bradley, J., & Sakimura, N. (2015). *JSON Web Token (JWT)* (RFC 7519). IETF. https://datatracker.ietf.org/doc/html/rfc7519

Microsoft. (s. f.). *ASP.NET Core Blazor*. Microsoft Learn. https://learn.microsoft.com/aspnet/core/blazor/

Microsoft. (s. f.). *Entity Framework Core*. Microsoft Learn. https://learn.microsoft.com/ef/core/

Pressman, R. S., & Maxim, B. R. (2020). *Software engineering: A practitioner's approach* (9.ª ed.). McGraw-Hill Education.

Provos, N., & Mazières, D. (1999). A future-adaptable password scheme. *Proceedings of the USENIX Annual Technical Conference*.

Sommerville, I. (2016). *Software engineering* (10.ª ed.). Pearson Education.

\newpage

## 12. ANEXOS

### Anexo A. Capturas de pantalla

1. ![Inicio de sesión](img/capturas/01-login.jpeg)
2. ![Recuperación de contraseña](img/capturas/03-recuperar-contrasena.png)
3. ![Nueva venta: buscador de productos, carrito y cobro](img/capturas/04-nueva-venta-busqueda.png)
4. ![Venta con pago mixto (efectivo y transferencia)](img/capturas/05-venta-pago-mixto.png)
5. ![Historial de ventas con filtros por fecha y estados](img/capturas/06-historial-ventas.png)
6. ![Detalle de venta](img/capturas/07-detalle-venta.png)

   ![Anulación de venta con motivo y opción de nota de crédito](img/capturas/08-anular-venta.png)
7. ![Listado de productos con indicador de stock bajo](img/capturas/09-productos-stock-bajo.png)
8. ![Formulario de producto con costo, margen y stock mínimo](img/capturas/10-producto-form.png)
9. ![Reposición de stock por escaneo](img/capturas/11-reponer-escaneo.png)
10. ![Baja de stock por motivo](img/capturas/12-baja-stock.png)
11. ![Gestión de categorías](img/capturas/13-categorias.png)
12. ![Gestión de medios de pago](img/capturas/14-medios-pago.png)
13. ![Facturación electrónica: configuración AFIP y comprobantes pendientes](img/capturas/15-facturacion.png)
14. ![Factura C en PDF con CAE y código QR](img/capturas/16-factura-pdf.png)
15. ![Nota de crédito C en PDF con comprobante asociado, CAE y QR](img/capturas/17-nota-credito.png)
16. ![Reportes de ventas con exportación a PDF y Excel](img/capturas/18-reportes.png)
17. ![Dashboard: indicadores, ventas por día y por medio de pago](img/capturas/19-dashboard-1.png)

    ![Dashboard: top de productos y ventas por categoría](img/capturas/20-dashboard-2.png)
18. ![Administración de usuarios con roles y estado](img/capturas/21-usuarios.png)
19. ![Auditoría: historial de operaciones con filtros](img/capturas/22-auditoria.png)

### Anexo B. Diagrama de arquitectura

```
Client (Blazor WebAssembly - PWA)
        | HTTP / JSON
Server (ASP.NET Core Web API)
        |
Business (servicios y reglas de negocio)
        |
Data (EF Core, repositorios)
        |
SQL Server
```

### Anexo C. Diagrama entidad-relación

![Diagrama entidad-relación del Sistema de Gestión para Almacén](img/der.png)

El diagrama se generó a partir de las entidades reales de la base de datos (alcance de esta versión). Incluye las tablas Usuario, TokenRecuperacion, Categoria, Producto, MovimientoStock, Venta, DetalleVenta, VentaPago, MedioPago, Comprobante y AuditoriaLog.
