# Guía de instalación paso a paso

## Requisitos previos

- Microsoft 365 Business/Enterprise (licencia con Power Apps y Power Automate)
- Acceso a un sitio SharePoint donde subir el Excel
- Permisos para crear flujos en Power Automate
- Power Apps Studio (make.powerapps.com)

---

## Paso 1 — Preparar el archivo Excel

1. Crear el archivo `SolicitudesCompras.xlsx` según la estructura en `data/EstructuraExcel.md`
2. En cada hoja, seleccionar el rango de datos → **Insertar → Tabla** → nombrarlas exactamente:
   - `tblSolicitudes`
   - `tblAprobadores`
   - `tblConfiguracion`
3. Subir el archivo a SharePoint:
   - Navegar al sitio SharePoint de tu equipo
   - Ir a **Documentos** → crear carpeta `SPI`
   - Subir el archivo ahí
4. Copiar la URL del archivo (la necesitarás al configurar las conexiones)

### Llenar la tabla `tblAprobadores`

Agregar una fila por cada área de la empresa:

| Area | N1_Email | N1_Nombre | N2_Email | N2_Nombre | N3_Email | N3_Nombre |
|------|----------|-----------|----------|-----------|----------|-----------|
| Marketing | supervisor@empresa.com | María García | director@empresa.com | Carlos López | cfo@empresa.com | Ana Torres |
| TI | jefe.ti@empresa.com | Luis Ramírez | director.ti@empresa.com | Pedro Soto | cfo@empresa.com | Ana Torres |
| Ventas | ... | ... | ... | ... | cfo@empresa.com | Ana Torres |

### Llenar la tabla `tblConfiguracion`

| Clave | Valor |
|-------|-------|
| UmbralN2 | 5000 |
| UmbralN3 | 50000 |
| MonedaBase | USD |
| DiasVencimiento | 5 |
| EmailNotificaciones | compras@empresa.com |
| NombreEmpresa | Mi Empresa |

---

## Paso 2 — Importar el flujo de Power Automate

1. Ir a **make.powerautomate.com**
2. Seleccionar **Mis flujos → Importar → Importar paquete**
   - Alternativamente, crear el flujo manualmente usando `flows/FlujoPrincipalAprobacion.json` como referencia
3. Configurar las **conexiones** requeridas:
   - **Excel Online (Business)** → apuntar al archivo en SharePoint
   - **Office 365 Outlook** → cuenta del servicio o del administrador
   - **Approvals** → conector nativo de Power Automate
4. Activar el flujo y copiar la **URL del trigger** (POST)

### Configurar la conexión Excel en el flujo

En cada acción de Excel del flujo, actualizar:
- **Location**: `SharePoint`
- **Document Library**: `Documentos`
- **File**: `/SPI/SolicitudesCompras.xlsx`
- **Table**: el nombre de tabla correspondiente

---

## Paso 3 — Crear la PowerApp

### Opción A: Importar desde YAML (recomendada si usas pac CLI)

```bash
# Instalar Power Apps CLI
npm install -g @microsoft/powerapps-cli

# Empaquetar los archivos YAML en un .msapp
pac canvas pack --sources ./powerapp --msapp SPI_Aprobaciones.msapp

# Importar en make.powerapps.com → Aplicaciones → Importar lienzo
```

### Opción B: Crear manualmente en Power Apps Studio

1. Ir a **make.powerapps.com → Crear → Aplicación de lienzo en blanco**
2. Nombrarla `SPI — Aprobaciones`
3. Crear 4 pantallas con los nombres exactos:
   - `pantalla_Inicio`
   - `pantalla_NuevaSolicitud`
   - `pantalla_DetalleSolicitud`
   - `pantalla_Historial`
4. Agregar las conexiones de datos:
   - **Excel Online (Business)** → apuntar a `SolicitudesCompras.xlsx`
   - **Office 365 Users** → para obtener datos del usuario actual
   - **Power Automate** → para disparar el flujo
5. Copiar las fórmulas y controles de cada archivo `.yaml` de `powerapp/screens/`

### Conectar PowerApp con el flujo

En la PowerApp, seleccionar **Acción → Power Automate → Agregar flujo**:
- Buscar y agregar el flujo `SPI — Flujo Principal de Aprobación`
- Esto crea el conector `flujoAprobacion` que se usa en el `OnSelect` del botón Enviar

Descomentar la llamada al flujo en `pantalla_NuevaSolicitud.yaml`:
```
flujoAprobacion.Run(
  solicitudID,
  usuarioActual.email,
  ...
)
```

---

## Paso 4 — Configurar permisos

### SharePoint
- Dar acceso de **Edición** al archivo Excel a todos los usuarios de la app
- O usar un **Service Account** dedicado para las conexiones del flujo

### Power Apps
- Compartir la app con los usuarios: **Compartir → Agregar personas**
- Los aprobadores también necesitan acceso a la app

### Power Automate
- Si el flujo usa un Service Account, asegurarse de que tenga licencia de Power Automate

---

## Paso 5 — Prueba de extremo a extremo

1. Abrir la PowerApp como usuario solicitante
2. Crear una solicitud con monto < $5,000 (1 nivel)
   - Verificar que llega email de confirmación al solicitante
   - Verificar que llega solicitud de aprobación al Supervisor
   - Aprobar como Supervisor → verificar que el estado cambia a "Aprobado"
3. Crear una solicitud con monto $10,000 (2 niveles)
   - Verificar que después de la aprobación N1 → el estado cambia a "Pendiente N2"
4. Crear una solicitud con monto $60,000 (3 niveles)
   - Verificar que pasa por los 3 niveles en secuencia

---

## Solución de problemas comunes

| Problema | Causa probable | Solución |
|----------|----------------|----------|
| La app no carga datos | Conexión Excel incorrecta | Revisar la URL del archivo y nombre de tablas |
| No llegan emails de aprobación | Conector Office 365 no autenticado | Re-autenticar la conexión en Power Automate |
| El flujo no se dispara | URL del trigger incorrecta en PowerApp | Reconectar el flujo desde Power Apps Studio |
| Botones Aprobar/Rechazar no aparecen | `nivelAprobadorActual = 0` | Verificar que el email del usuario coincide con el aprobador en Excel |
| Error en Patch de Excel | Tabla sin AutoSave | Activar AutoSave en el archivo Excel |
