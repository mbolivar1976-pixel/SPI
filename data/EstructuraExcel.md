# Estructura del archivo Excel

## Archivo: `SolicitudesCompras.xlsx`
Ubicación recomendada: `SharePoint > Documentos > SPI > SolicitudesCompras.xlsx`

---

## Hoja 1: `Solicitudes`

Esta es la tabla principal. Crear como **Tabla de Excel** con el nombre `tblSolicitudes`.

| Columna               | Tipo       | Descripción                                         | Ejemplo                     |
|-----------------------|------------|-----------------------------------------------------|-----------------------------|
| `ID`                  | Texto      | Identificador único auto-generado por el flujo      | `SOL-2024-00045`            |
| `FechaSolicitud`      | Fecha/hora | Fecha de creación de la solicitud                   | `2024-03-15 09:30`          |
| `Solicitante`         | Texto      | Nombre completo del solicitante                     | `Juan Pérez`                |
| `EmailSolicitante`    | Texto      | Email corporativo del solicitante                   | `jperez@empresa.com`        |
| `Area`                | Texto      | Área o departamento del solicitante                 | `Marketing`                 |
| `CentroCosto`         | Texto      | Centro de costo a cargar                            | `CC-MKT-001`                |
| `TipoGasto`           | Texto      | Capex / Opex / Marketing / Viajes / Servicios / Otro| `Opex`                      |
| `Proveedor`           | Texto      | Nombre del proveedor o prestador                    | `Proveedor XYZ S.A.`        |
| `Descripcion`         | Texto      | Descripción detallada de lo que se compra           | `Suscripción anual Salesforce`|
| `Monto`               | Número     | Monto total solicitado (sin símbolo)                | `12500.00`                  |
| `Moneda`              | Texto      | Moneda (MXN, USD, EUR)                              | `USD`                       |
| `Justificacion`       | Texto      | Justificación del negocio                           | `Necesario para campaña Q2` |
| `UrlAdjunto`          | Texto      | URL del archivo adjunto en SharePoint               | `https://empresa.sp.com/...`|
| `Estado`              | Texto      | Estado actual del ciclo de vida                     | `Pendiente N1`              |
| `NivelesRequeridos`   | Número     | Número de niveles calculado por el flujo (1, 2 o 3) | `2`                         |
| `N1_Aprobador`        | Texto      | Email del aprobador Nivel 1                         | `mgomez@empresa.com`        |
| `N1_Decision`         | Texto      | Aprobado / Rechazado / Pendiente                    | `Aprobado`                  |
| `N1_Fecha`            | Fecha/hora | Fecha de decisión N1                                | `2024-03-16 10:15`          |
| `N1_Comentarios`      | Texto      | Comentarios del aprobador N1                        | `OK, proceder`              |
| `N2_Aprobador`        | Texto      | Email del aprobador Nivel 2                         | `dlopez@empresa.com`        |
| `N2_Decision`         | Texto      | Aprobado / Rechazado / Pendiente                    | `Pendiente`                 |
| `N2_Fecha`            | Fecha/hora | Fecha de decisión N2                                |                             |
| `N2_Comentarios`      | Texto      | Comentarios del aprobador N2                        |                             |
| `N3_Aprobador`        | Texto      | Email del aprobador Nivel 3 (CFO)                   |                             |
| `N3_Decision`         | Texto      | Aprobado / Rechazado / Pendiente                    |                             |
| `N3_Fecha`            | Fecha/hora | Fecha de decisión N3                                |                             |
| `N3_Comentarios`      | Texto      | Comentarios del aprobador N3                        |                             |
| `FechaResolucion`     | Fecha/hora | Fecha en que se cerró definitivamente la solicitud  | `2024-03-17 14:00`          |
| `FlowRunID`           | Texto      | ID interno del run de Power Automate (para debug)   |                             |

---

## Hoja 2: `Aprobadores`

Catálogo de aprobadores por área. Crear como tabla `tblAprobadores`.

| Columna        | Tipo   | Descripción                                  |
|----------------|--------|----------------------------------------------|
| `Area`         | Texto  | Nombre del área (debe coincidir con Solicitudes) |
| `N1_Email`     | Texto  | Email del supervisor / jefe directo          |
| `N1_Nombre`    | Texto  | Nombre del supervisor                        |
| `N2_Email`     | Texto  | Email del director del área                  |
| `N2_Nombre`    | Texto  | Nombre del director                          |
| `N3_Email`     | Texto  | Email del CFO / aprobador financiero final   |
| `N3_Nombre`    | Texto  | Nombre del CFO                               |

---

## Hoja 3: `Configuracion`

Parámetros del sistema. Crear como tabla `tblConfiguracion`.

| Clave                  | Valor        | Descripción                                    |
|------------------------|--------------|------------------------------------------------|
| `UmbralN2`             | `5000`       | Monto mínimo para requerir Nivel 2 (en USD)    |
| `UmbralN3`             | `50000`      | Monto mínimo para requerir Nivel 3 (en USD)    |
| `MonedaBase`           | `USD`        | Moneda base del sistema                        |
| `DiasVencimiento`      | `5`          | Días antes de enviar recordatorio al aprobador |
| `EmailNotificaciones`  | `compras@empresa.com` | CC en todas las notificaciones         |
| `NombreEmpresa`        | `Mi Empresa` | Aparece en los correos de notificación         |

---

## Notas importantes

1. **Nombrar las tablas exactamente** como se indica (`tblSolicitudes`, `tblAprobadores`, `tblConfiguracion`) — los flujos de Power Automate y la PowerApp usan estos nombres.
2. El archivo debe estar en **SharePoint o OneDrive for Business** (no OneDrive personal) para que Power Automate pueda monitorearlo.
3. Activar **AutoSave** en el archivo para garantizar que Power Automate detecte cambios inmediatamente.
