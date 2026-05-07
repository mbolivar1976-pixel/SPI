# Configuración de umbrales de aprobación

Los umbrales son los montos que determinan cuántos niveles de aprobación requiere una solicitud.

## Umbrales actuales (moneda base: USD)

| Rango de monto         | Niveles | Aprobadores requeridos         |
|------------------------|---------|--------------------------------|
| $0 — $4,999.99         | 1       | Supervisor (N1)                |
| $5,000 — $49,999.99    | 2       | Supervisor (N1) + Director (N2)|
| $50,000 en adelante    | 3       | N1 + N2 + CFO (N3)            |

## Cómo cambiar los umbrales

### Opción 1: Desde Excel (sin tocar código)

1. Abrir `SolicitudesCompras.xlsx`
2. Ir a la hoja `Configuracion`
3. Modificar los valores:
   - `UmbralN2` → monto mínimo para requerir Nivel 2
   - `UmbralN3` → monto mínimo para requerir Nivel 3
4. Guardar el archivo

Los cambios se reflejan automáticamente en la PowerApp la próxima vez que se inicie sesión (el `App.OnStart` recarga la configuración).

### Opción 2: Valores de ejemplo para diferentes empresas

**PyME (rangos conservadores):**
| Clave | Valor |
|-------|-------|
| UmbralN2 | 1000 |
| UmbralN3 | 10000 |

**Empresa mediana:**
| Clave | Valor |
|-------|-------|
| UmbralN2 | 5000 |
| UmbralN3 | 50000 |

**Corporativo grande:**
| Clave | Valor |
|-------|-------|
| UmbralN2 | 25000 |
| UmbralN3 | 250000 |

## Notas importantes

- `UmbralN2` debe ser siempre menor que `UmbralN3`
- Los umbrales aplican en la moneda base configurada en `MonedaBase`
- Si los usuarios pueden solicitar en otras monedas (MXN, EUR), considera si los umbrales aplican antes o después de la conversión. La implementación actual compara el monto tal como se ingresó, sin conversión.
- Para agregar conversión de moneda, conectar una fuente de tipos de cambio (ej. Azure Maps Currency, o una tabla manual en Excel) y ajustar la lógica en `App.OnStart`.
