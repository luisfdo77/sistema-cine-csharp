# Sistema de Cine en C# (Windows Forms + SQL Server)

![Menú principal](imagenes/01-menu-principal.png)

## Creador

**Luis Fernando López Robles**
Ingeniería en Sistemas de Información – Universidad de Sonora

## Descripción

Aplicación de escritorio en **C# con Windows Forms** para administrar la operación de una cadena de cines. Se conecta a una base de datos **SQL Server** y tiene un **menú principal** con una pantalla por cada catálogo. En cada pantalla se puede **agregar, editar, eliminar y consultar** registros (CRUD):

| Módulo | Qué administra |
|---|---|
| **Clientes** | Nombre, celular, correo y ciudad del cliente |
| **Clasificación** | Clasificaciones de películas (clave y descripción) |
| **Género** | Géneros de películas |
| **Película** | Películas con su género, clasificación y duración |
| **Sucursal** | Sucursales del cine con su dirección y ciudad |
| **Sala** | Salas de cada sucursal (número, tipo de sala y cantidad de asientos) |
| **Tipo de Boleto** | Tipos de boleto y su precio |
| **Ubicaciones** | Estados y ciudades, cada uno en su propia sección |
| **Función** | Película, sala, fecha y hora de cada función |
| **Venta** | Venta de boletos a un cliente para una función. El precio se toma del tipo de boleto |

Cada pantalla valida los datos antes de guardar (campos obligatorios, números válidos, selección en las listas) y pide confirmación antes de eliminar.

## Tecnologías

- C# – .NET Framework 4.8
- Windows Forms
- SQL Server Express
- ADO.NET (`SqlDataAdapter`, `SqlCommandBuilder`, `DataTable`)
- Visual Studio (solución en formato `.slnx`)

## Estructura del proyecto

```
Cine.slnx                 → Solución de Visual Studio
Cine/
├── Program.cs            → Punto de entrada; abre el menú principal
├── FrmPrincipal.cs       → Menú principal con un botón por módulo
├── FrmCliente.cs
├── FrmClasficacion.cs
├── FrmGenero.cs
├── FrmPelicula.cs
├── FrmSucursal.cs
├── FrmSala.cs
├── FrmTipoBoleto.cs
├── FrmUbicacion.cs       → Estados y ciudades
├── FrmFuncion.cs
├── FrmVenta.cs
├── *.Designer.cs / *.resx → Diseño de cada ventana
└── App.config
database/                 → Script de la base de datos
imagenes/                 → Capturas de pantalla
```

## Requisitos

- **Windows** (Windows Forms solo funciona en Windows; en Mac se puede usar una máquina virtual).
- **Visual Studio** con la carga de trabajo *Desarrollo de escritorio de .NET*.
- **.NET Framework 4.8**.
- **SQL Server 2025 Express**, instalado con el nombre de instancia `SQLEXPRESS`. El script se generó con esta versión.
- **SQL Server Management Studio (SSMS)**, para crear la base de datos.

## Configuración de la base de datos

1. Abre SSMS y conéctate a `.\SQLEXPRESS` con **Autenticación de Windows**.
2. Abre el script `database/Cine.sql` y ejecútalo (**F5**). Se crea la base de datos **`Cine`** con sus tablas:
   `Estado`, `Ciudad`, `Cliente`, `Clasificacion`, `Genero`, `Pelicula`, `Sucursal`, `Sala`, `TipoBoleto`, `Funcion` y `Venta`, con sus llaves primarias y foráneas. El script solo crea la estructura y las tablas quedan vacías.
3. La aplicación se conecta con esta cadena de conexión, que está en cada formulario:
   ```
   Server=.\SQLEXPRESS;Database=Cine;Integrated Security=True;TrustServerCertificate=True;
   ```
   Si tu SQL Server tiene otro nombre de instancia, cambia `.\SQLEXPRESS` en la variable `cadenaConexion` de cada formulario.

> **Orden recomendado para capturar datos:** las tablas dependen unas de otras, así que conviene llenarlas en este orden: Ubicaciones (estados y luego ciudades) → Clasificación y Género → Película → Sucursal → Sala → Tipo de Boleto → Cliente → Función → Venta.

## Instalación y ejecución

1. Clona el repositorio:
   ```bash
   git clone https://github.com/luisfdo77/sistema-cine-csharp.git
   ```
2. Abre `Cine.slnx` en Visual Studio.
3. Crea la base de datos como se explica arriba.
4. Presiona **F5** (o **Iniciar**) para compilar y ejecutar.

## Uso

1. En el **menú principal**, elige el módulo que quieres administrar.
2. Presiona **Nuevo** para capturar un registro o selecciónalo en la tabla y presiona **Editar** para modificarlo.
3. Presiona **Guardar** para grabar los cambios en la base de datos, o **Cancelar** para descartarlos.
4. Para borrar, selecciona el registro y presiona **Eliminar**; el sistema pide confirmación.
5. **Obtener Datos** vuelve a cargar la información desde la base de datos.
6. **Salir** cierra la ventana o, en el menú principal, la aplicación.

## Imágenes

**Menú principal**

![Menú principal](imagenes/01-menu-principal.png)

**Catálogo de películas**

![Películas](imagenes/02-peliculas.png)

**Funciones**

![Funciones](imagenes/03-funciones.png)

**Venta de boletos**

![Venta](imagenes/04-venta.png)
