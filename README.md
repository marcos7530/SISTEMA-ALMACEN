# Sistema POS - Punto de Venta

## Cómo levantar el sistema

### Requisitos

- .NET SDK 10.0
- SQL Server 2019+ o LocalDB (viene con Visual Studio)

```powershell
dotnet --version    # Debe mostrar 10.0.x
sqllocaldb info     # Debe listar MSSQLLocalDB
```

### Pasos

1. Clonar el repositorio y entrar a la carpeta:

```powershell
git clone <url-del-repositorio>
cd SISTEMA-ALMACEN
```

2. Restaurar paquetes:

```powershell
dotnet restore SistemaAlmacen.slnx
```

3. (Opcional) Cambiar la cadena de conexión en `src/SistemaAlmacen.Server/appsettings.json`. Por defecto usa LocalDB:

```
Server=(localdb)\mssqllocaldb;Database=SistemaAlmacen;Trusted_Connection=True;MultipleActiveResultSets=true
```

4. Ejecutar:

```powershell
dotnet run --project src/SistemaAlmacen.Server
```

Las migraciones y los datos iniciales se aplican solos al arrancar. El servidor hospeda la API y el cliente Blazor.

5. Abrir en el navegador:

- https://localhost:7291
- http://localhost:5086

### Usuario inicial

| Campo | Valor |
|-------|-------|
| Email | `admin@sistema.local` |
| Contraseña | `Admin123!` |
