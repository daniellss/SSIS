# Guía de Migración: SSIS 2008 a SSIS 2019 / VS 2022

Esta guía describe los pasos necesarios para migrar el proyecto SSIS `Sci.Ceet.PagosOnline.Backgrounds` de Visual Studio 2008 (SQL Server 2008 R2) a Visual Studio 2022 (SQL Server 2019).

Debido a que el proyecto contiene tareas de script (`Script Tasks`) compiladas con versiones antiguas de .NET Framework y archivos de proyecto en formato antiguo, la migración requiere pasos manuales dentro de Visual Studio.

## Requisitos Previos

1.  **Visual Studio 2022** instalado.
2.  **SQL Server Integration Services Projects** extension para VS 2022 instalada (descargar desde el Marketplace de VS).
3.  **Microsoft OLE DB Driver for SQL Server (MSOLEDBSQL)** instalado en la máquina de desarrollo y en el servidor destino (SQL Server 2019). El driver `SQLNCLI10.1` (Native Client) está deprecado.

## Paso 1: Actualización del Proyecto

1.  Abra **Visual Studio 2022**.
2.  Abra el archivo de solución `SSIS/Sci.Ceet.PagosOnline.Backgrounds/Sci.Ceet.PagosOnline.Backgrounds.sln`.
3.  Visual Studio detectará que es un proyecto antiguo y lanzará el **Asistente de actualización unidireccional** (One-way upgrade).
    *   Acepte la actualización. Esto modificará el archivo `.dtproj` para que sea compatible con las nuevas versiones de VS.
    *   Si aparece un informe de migración, revise si hay errores críticos (normalmente advertencias sobre proveedores deprecados).

## Paso 2: Configurar la Versión Destino (Target Server Version)

1.  En el **Explorador de Soluciones**, haga clic derecho sobre el proyecto `Sci.Ceet.PagosOnline.Backgrounds` y seleccione **Propiedades**.
2.  Vaya a **Configuration Properties** -> **General**.
3.  Busque la propiedad **TargetServerVersion**.
4.  Cámbiela a **SQL Server 2019**.
5.  Haga clic en **Aplicar** y **Aceptar**.

## Paso 3: Actualizar Administradores de Conexión (Connection Managers)

El proyecto original utiliza `SQLNCLI10.1` (SQL Server Native Client 10.0), el cual no es recomendado para SQL Server 2019. Se recomienda migrar a `MSOLEDBSQL`.

1.  Abra cada paquete `.dtsx` (doble clic).
2.  En el panel **Administradores de conexión** (parte inferior), identifique las conexiones OLE DB (ej. `NIGHTWOLF\SQL2008R2...`).
3.  Haga clic derecho -> **Editar**.
4.  En la ventana de edición, cambie el **Proveedor** (Provider):
    *   De: `Native OLE DB\SQL Server Native Client 10.0`
    *   A: `Native OLE DB\Microsoft OLE DB Driver for SQL Server` (asegúrese de tenerlo instalado).
5.  Pruebe la conexión (**Test Connection**).
6.  Repita para todos los paquetes.

**Nota:** He actualizado automáticamente los archivos de configuración `.dtsConfig` en la carpeta `Config/` para usar `Provider=MSOLEDBSQL`. Sin embargo, es necesario validar que las conexiones dentro del paquete coincidan.

## Paso 4: Recompilar Tareas de Script (Script Tasks)

Este es el paso más crítico. Las tareas de script actuales están compiladas con C# 3.5 (VS 2008). SQL Server 2019 requiere una versión más reciente (ej. .NET 4.7).

1.  Abra el paquete (ej. `ConsultasPagos.dtsx`).
2.  Localice la **Script Task** (ej. "Llamar servicio de consulta de pagos").
3.  Haga doble clic o clic derecho -> **Editar**.
4.  En el editor de la tarea de script, asegúrese de que el lenguaje sea **Microsoft Visual C#**.
5.  Haga clic en el botón **Edit Script...** (Editar script).
    *   Esto abrirá una nueva ventana de Visual Studio (VSTA) con el código del script.
    *   Visual Studio intentará actualizar el proyecto del script (.csproj interno) a la versión actual de .NET Framework.
6.  En la ventana de VSTA, vaya al menú **Build** -> **Build ST_...** (Compilar).
7.  Verifique que no haya errores de compilación.
    *   Si hay referencias rotas, puede que necesite eliminarlas y volver a agregarlas (especialmente referencias a servicios WCF o DLLs externas).
    *   El código actual usa `System.ServiceModel` y `BasicHttpBinding`, lo cual es compatible con versiones nuevas de .NET, pero verifique las referencias.
8.  Cierre la ventana de VSTA (File -> Exit).
9.  Haga clic en **OK** en el editor de la tarea de script. **Esto guardará el binario recompilado dentro del paquete.**
10. Guarde el paquete `.dtsx`.
11. Repita este proceso para **todas** las Script Tasks en todos los paquetes.

## Paso 5: Despliegue y Pruebas

1.  Una vez actualizados todos los paquetes, compile el proyecto completo (Build -> Build Solution).
2.  Verifique que se genera el archivo `.ispac` (si usa Project Deployment Model) o los `.dtsx` actualizados.
3.  Pruebe la ejecución en el entorno de desarrollo apuntando a una base de datos de pruebas en SQL Server 2019.

## Resumen de Cambios Automáticos Realizados

Como parte de esta asistencia, se han modificado los archivos en la carpeta `Config/`:
*   Se actualizó el `Provider` en las cadenas de conexión de `SQLNCLI10.1` a `MSOLEDBSQL`.
*   Se creó una copia de seguridad de la configuración original en `Config_Backup/`.
