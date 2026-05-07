# SPI — Flujo de Aprobación de Compras y Gastos

Sistema de aprobación de solicitudes de compra/gasto construido sobre Power Platform + Excel.

## Arquitectura

```
Solicitante (PowerApp)
        │
        ▼
Excel en SharePoint ──► Power Automate (trigger on-change)
                                │
                    ┌───────────┴────────────┐
                    │                        │
              < $5,000                  $5,000 – $49,999
              1 nivel                   2 niveles
              (Supervisor)              (Supervisor → Director)
                    │                        │
                    └──────────┬─────────────┘
                               │
                          ≥ $50,000
                          3 niveles
                          (Supervisor → Director → CFO)
                               │
                               ▼
                    Notificación final (Teams/Email)
```

## Estructura de carpetas

```
/
├── powerapp/
│   ├── App.yaml                     # Configuración global y fórmulas compartidas
│   └── screens/
│       ├── Inicio.yaml              # Dashboard del usuario
│       ├── NuevaSolicitud.yaml      # Formulario de nueva solicitud
│       ├── DetalleSolicitud.yaml    # Vista de detalle + botones aprobar/rechazar
│       └── Historial.yaml          # Historial con filtros
├── flows/
│   └── FlujoPrincipalAprobacion.json  # Definición del flow de Power Automate
├── data/
│   └── EstructuraExcel.md           # Esquema de tablas de Excel
└── docs/
    ├── SETUP.md                     # Guía de instalación paso a paso
    └── UMBRALES.md                  # Configuración de umbrales de monto
```

## Umbrales de aprobación (configurables)

| Monto solicitado  | Nivel 1       | Nivel 2    | Nivel 3 |
|-------------------|---------------|------------|---------|
| < $5,000          | Supervisor    | —          | —       |
| $5,000 – $49,999  | Supervisor    | Director   | —       |
| ≥ $50,000         | Supervisor    | Director   | CFO     |

Para cambiar los umbrales: ver `docs/UMBRALES.md`.

## Estados del ciclo de vida

```
Borrador → Pendiente N1 → [Pendiente N2] → [Pendiente N3] → Aprobado
                     └──────────────────────────────────────► Rechazado
```

## Requisitos previos

- Microsoft 365 con licencia que incluya Power Apps y Power Automate
- Permisos para crear listas/archivos en SharePoint
- Excel alojado en SharePoint o OneDrive for Business (no personal)

## Inicio rápido

Ver `docs/SETUP.md` para la guía completa de configuración.
