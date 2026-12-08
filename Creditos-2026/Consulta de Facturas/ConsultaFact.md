# Consulta de Facturas — `GET /ConsultaFact`

**Ticket:** 4266 (antes 1331 y 1557)
**Módulo:** Crédito y Cobranza — Consulta de Facturas (la usan varios módulos; el cambio lo pidió Tesorería)
**Proyecto:** RestADOSACyc
**Autor:** SIS10 — JASS
**Fecha implementación:** 2026-12-08
**Estatus:** Implementado (falta compilar y que el front muestre la columna) 🟡

---

## 1. Resumen del cambio

- **Nueva columna `FacGlobal` (Factura Global):** en las ventas de contado (remisiones) regresa el folio de la **Factura Global** que incluyó esa venta. Es el mismo dato que muestra el campo *Fact Global* en modo carácter (consulta de ventas de contado: Tipo de Venta 2 + folio).
- **Solo aplica a contado.** La Factura Global se genera desde el corte de caja con las ventas de ticket y de contado, y deja su folio en cada remisión. Las facturas de crédito no tienen ese dato y no pueden pertenecer a una global, así que en ellas `FacGlobal` sale vacía.
- Con esto Tesorería ya no tiene que entrar al modo carácter para saber en qué factura global quedó una venta.
- Se conserva todo lo anterior del servicio: cancelación, refacturación y sustitución (ticket 1557).

> ℹ️ El contrato no cambia: solo se agrega un campo al final de cada registro de `ttFactura`.

---

## 2. Endpoint

**URL base:** `http://192.0.1.14:8817/RestADOSACyc/rest/RestADOSACyc`

**Consulta:** `GET /ConsultaFact?Factura=&Cliente=&Vendedor=&FechaIni=&FechaFin=`
- Body: no aplica
- Regresa remisiones (contado) y facturas (crédito) en una sola lista

---

## 3. Ejemplos de URL

```
# Por folio (busca el folio en remisiones Y en facturas)
GET .../ConsultaFact?Factura=0512345

# Por cliente y rango de fechas
GET .../ConsultaFact?Cliente=30145&FechaIni=2026-11-01&FechaFin=2026-11-30

# Por vendedor y rango de fechas
GET .../ConsultaFact?Vendedor=0123&FechaIni=2026-11-01&FechaFin=2026-11-30

# Todas las facturas de crédito del rango (sin vendedor)
GET .../ConsultaFact?FechaIni=2026-12-01&FechaFin=2026-12-08
```

---

## 4. Parámetros de entrada (Query String)

> ✅ = Requerido · ❌ = Opcional · Prioridad de filtro: `Factura` → `Cliente` → `Vendedor` / solo fechas

**`Factura`** · STRING · ❌ — Folio de la remisión o factura
- Ej: `"0512345"` · Vacío o `"0"` = no filtra por folio
- Si viene, se ignoran los demás parámetros (incluidas las fechas)

**`Cliente`** · INTEGER · ❌ — Número de cliente (`Id-Cliente`)
- Ej: `30145` · Vacío o `0` = no filtra por cliente
- Requiere `FechaIni` y `FechaFin`

**`Vendedor`** · STRING · ❌ — Clave del vendedor (`Id-Vendedor`)
- Ej: `"0123"` · Vacío o `"0"` = **solo facturas de crédito** del rango (todas); las remisiones necesitan vendedor
- Requiere `FechaIni` y `FechaFin`

**`FechaIni`** · DATE · ✅ (salvo con `Factura`) — Fecha inicial de registro (`FecReg`), formato `AAAA-MM-DD`

**`FechaFin`** · DATE · ✅ (salvo con `Factura`) — Fecha final de registro (`FecReg`), formato `AAAA-MM-DD`

---

## 5. Body

No aplica (GET).

---

## 6. Reglas de la consulta

**Orden de búsqueda**

1. Con `Factura`: todas las remisiones y facturas con ese folio.
2. Sin `Factura` y con `Cliente`: remisiones y facturas del cliente entre `FechaIni` y `FechaFin`.
3. Sin `Factura` ni `Cliente`:
   - Remisiones del `Vendedor` en el rango.
   - Facturas del `Vendedor` en el rango; si no viene vendedor, todas las facturas del rango.

**Reglas de los campos**

- Primero se listan las remisiones (`Tipo = "R"`) y después las facturas (`Tipo = "F"`).
- `FacGlobal` se llena solo en remisiones con el folio de la Factura Global; vacío si la remisión aún no se incluye en una global. En facturas siempre vacío.
- `Cancelada = true` cuando el documento tiene fecha de cancelación.
- `Refacturada = true` cuando el documento fue sustituido por otro folio (`FolioSustituto`).
- `SustituyeA` trae el folio original cuando este documento sustituye a otro.
- Quién refacturó = el usuario que canceló el original, porque la sustitución cancela el original y el documento no guarda el usuario que lo generó.
- `FacturaSustituto` (solo facturas) se mantiene como antes para el front:
  - Búsqueda por folio = folio al que **sustituye**.
  - Búsqueda por cliente o vendedor = folio **por el que fue sustituida**.
  - En remisiones sale vacío.
- `Vendedor` = clave del vendedor + nombre del empleado; si no hay empleado, clave + iniciales.

---

## 7. Respuestas

**El servicio responde `200`** con la lista en `ttFactura`. Si no hay resultados, la lista sale vacía.

**No regresa `IdError` ni `Respuesta`:** la tabla va directo en el body.

**Sin resultados** cuando:
- El folio no existe.
- Falta `FechaIni` / `FechaFin` en búsquedas por cliente o vendedor.
- El rango no tiene documentos.

---

## 8. Campos de response

**`ttFactura`** (0 a N registros)

**`IdFactura`** · STRING — Folio de la remisión o factura
**`IdCliente`** · INTEGER — Número de cliente
**`RazonSocial`** · STRING — Razón social del documento
**`FechaFac`** · DATE — Fecha de registro del documento
**`Vendedor`** · STRING — Clave del vendedor + nombre (o iniciales)
**`TotalFac`** · DECIMAL — Total del documento
**`FechaCancelacion`** · DATE — Fecha de cancelación; `null` si no está cancelado
**`UsuarioCancelacion`** · STRING — Usuario que canceló
**`FacturaSustituto`** · STRING — Solo facturas; ver regla en la sección 6
**`Tipo`** · STRING — `F` = Factura (crédito); `R` = Remisión (contado)
**`Cancelada`** · BOOLEAN — `true` = documento cancelado; `false` = vigente
**`NombreUsuCancelacion`** · STRING — Nombre del usuario que canceló
**`MotivoCancSAT`** · STRING — Motivo de cancelación ante el SAT
**`MotivoCancelacion`** · STRING — Motivo capturado al cancelar
**`Refacturada`** · BOOLEAN — `true` = fue sustituido por otro folio; `false` = no
**`FolioSustituto`** · STRING — Folio que sustituyó a este documento
**`FechaSustituto`** · DATE — Fecha de registro del folio sustituto
**`UsuarioRefact`** · STRING — Usuario que hizo la refacturación
**`NombreUsuRefact`** · STRING — Nombre del usuario que refacturó
**`SustituyeA`** · STRING — Folio original al que sustituye este documento
**`UsuarioSustituye`** · STRING — Usuario que hizo la sustitución (canceló el original)
**`NombreUsuSustituye`** · STRING — Nombre de ese usuario
**`FacGlobal`** · STRING — 🆕 4266 · Folio de la Factura Global que incluyó la remisión; vacío en facturas de crédito o si aún no hay global

---

## 9. Ejemplos de response

**`GET /ConsultaFact?Factura=0512345`** (remisión de contado incluida en una factura global)

```json
{
  "ttFactura": [
    {
      "IdFactura": "0512345",
      "IdCliente": 1,
      "RazonSocial": "PUBLICO EN GENERAL",
      "FechaFac": "2026-11-28",
      "Vendedor": "0123 NOMBRE DEL VENDEDOR",
      "TotalFac": 1856.40,
      "FechaCancelacion": null,
      "UsuarioCancelacion": "",
      "FacturaSustituto": "",
      "Tipo": "R",
      "Cancelada": false,
      "NombreUsuCancelacion": "",
      "MotivoCancSAT": "",
      "MotivoCancelacion": "",
      "Refacturada": false,
      "FolioSustituto": "",
      "FechaSustituto": null,
      "UsuarioRefact": "",
      "NombreUsuRefact": "",
      "SustituyeA": "",
      "UsuarioSustituye": "",
      "NombreUsuSustituye": "",
      "FacGlobal": "0098765"
    }
  ]
}
```

**`GET /ConsultaFact?Cliente=30145&FechaIni=2026-11-01&FechaFin=2026-11-30`** (factura de crédito: `FacGlobal` vacía)

```json
{
  "ttFactura": [
    {
      "IdFactura": "0098001",
      "IdCliente": 30145,
      "RazonSocial": "CLIENTE DE EJEMPLO SA DE CV",
      "FechaFac": "2026-11-15",
      "Vendedor": "0123 NOMBRE DEL VENDEDOR",
      "TotalFac": 25400.00,
      "FechaCancelacion": null,
      "UsuarioCancelacion": "",
      "FacturaSustituto": "",
      "Tipo": "F",
      "Cancelada": false,
      "NombreUsuCancelacion": "",
      "MotivoCancSAT": "",
      "MotivoCancelacion": "",
      "Refacturada": false,
      "FolioSustituto": "",
      "FechaSustituto": null,
      "UsuarioRefact": "",
      "NombreUsuRefact": "",
      "SustituyeA": "",
      "UsuarioSustituye": "",
      "NombreUsuSustituye": "",
      "FacGlobal": ""
    }
  ]
}
```

**Sin resultados**

```json
{
  "ttFactura": []
}
```

---

## 10. Flujo sugerido en el front

1. Agregar la columna **Factura Global** al grid de la Consulta de Facturas usando `FacGlobal`.
2. Mostrarla con valor solo cuando `Tipo = "R"`; en `Tipo = "F"` dejarla vacía o con guion.
3. Opcional: al dar clic en el folio de `FacGlobal`, consultar `GET /ConsultaFact?Factura=<FacGlobal>` para ver la factura global.

---

## 11. Tablas relacionadas

| Tabla      | Campo        | Uso en el servicio                    |
|------------|--------------|---------------------------------------|
| `Remision` | `FacGlobal`  | Folio de la Factura Global (contado)  |
| `Remision` | `Id-Remision`| Ventas de contado                     |
| `Factura`  | `Id-Factura` | Facturas de crédito y facturas global |

---

**Desarrollado por:** SIS10 - JASS
