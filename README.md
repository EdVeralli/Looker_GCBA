# Looker Studio - GA4 GCBA

## Descripción

Documentación práctica para armar **dashboards en Looker Studio** que consumen
**Google Analytics 4** del sitio `buenosaires.gob.ar`.

El foco principal es resolver un caso muy frecuente: que las páginas que existen
tanto en su URL actual como bajo el prefijo histórico `/gcaba_historico/...`
aparezcan **unificadas** en el reporte, en vez de partidas en dos.

---

## El problema

En GA4 de `buenosaires.gob.ar`, una misma página puede tener **dos paths
distintos** porque algunas conviven con su versión histórica:

```
/educacion/gestion-cultural/museos/bernasconi
/gcaba_historico/educacion/gestion-cultural/museos/bernasconi
```

Si en Looker filtramos por la dimensión estándar `Ruta de página y clase de
pantalla`, vamos a tener **dos filas distintas** para la misma página, y al
filtrar tenemos que escribir las dos URLs con OR.

---

## La solución: campo calculado `unificado_urls`

Se crea un **campo calculado** que normaliza el path quitando el prefijo
`/gcaba_historico` cuando está al inicio. Una vez normalizado, las dos versiones
quedan colapsadas en una sola.

### Fórmula

```
REGEXP_REPLACE(Ruta de la página + cadena de consulta, "^/gcaba_historico", "")
```

### Cómo se crea (Filtro02.png)

1. En el panel derecho del informe, ir a **"Todos los campos"** del data source
   (buenosaires.gob.ar - user ID - GA4).
2. **+ Añadir campo** → escribir:
   - **Nombre del campo**: `unificado_urls`
   - **Fórmula** (pegar tal cual):
     ```
     REGEXP_REPLACE(Ruta de la página + cadena de consulta, "^/gcaba_historico", "")
     ```
3. Guardar. Queda disponible como una dimensión más, con el ID que Looker le
   asigna automáticamente (ej: `calc_pc0o1m003d`).

> Ver captura: [Filtro02.png](Filtro02.png)

---

## Cómo usar el campo en un filtro de página (Filtro01.png)

Una vez creado `unificado_urls`, podés filtrar el dashboard de cualquier
visualización usándolo como dimensión.

### Ejemplo: Museo Bernasconi

1. Seleccionar el componente (gráfico/tabla).
2. En **Filtrar** → **+ Añadir filtro** → **Crear un filtro**.
3. Configurar la cláusula:

   | Campo | Valor |
   |---|---|
   | Acción | `Incluir` |
   | Dimensión | `unificado_urls` |
   | Operador | `Contiene` |
   | Valor | `/educacion/gestion-cultural/museos/bernasconi` |

4. Guardar el filtro (puede ponerle un nombre, ej: `resp_bercloo`).

> Ver captura: [Filtro01.png](Filtro01.png)

Con este filtro, el componente cuenta a la vez los hits del path nuevo y los del
path histórico — sin necesidad de escribir un OR.

---

## Looker testigo

Hay un Looker de referencia que ya tiene este patrón aplicado para distintas
secciones del sitio:

**Looker Testigo (unifica `/gcaba_historico` con las demás URLs)**

https://datastudio.google.com/reporting/5a050d7e-16a6-4cc9-b74d-b4831f26da8e/page/QdOGC

Sirve como base para clonar/copiar cuando hay que armar un dashboard nuevo: ya
trae el campo calculado y ejemplos de filtros.

---

## Archivos del repo

| Archivo | Contenido |
|---|---|
| `Looker.txt` | Nota original con el link al Looker testigo y la fórmula. |
| `Filtro01.png` | Captura del filtro `Contiene` aplicado sobre `unificado_urls`. |
| `Filtro02.png` | Captura del campo calculado `unificado_urls` siendo creado. |
| `README.md` | Este archivo. |

---

## Notas

- La fórmula usa **`Ruta de la página + cadena de consulta`** (no solo "Ruta
  de la página"), así también queda normalizado cuando hay query strings.
- `REGEXP_REPLACE` es **case-sensitive**; el path histórico siempre viene en
  minúscula (`/gcaba_historico`), así que está bien así.
- Este campo no afecta el data source compartido si lo creás como **campo de
  informe** (scope: este informe). Si querés que esté disponible en otros
  reportes, hay que crearlo a nivel del data source.

---

## Relación con otros repos

Este patrón también se aplicó del lado del Python en
[Metricas_Web_Mensual / Ranking_Paginas_GA4.py](https://github.com/EdVeralli/Metricas_Web_Mensual/blob/main/Ranking_paginas/src/Ranking_Paginas_GA4.py)
para que el ranking de páginas del sitio agrupe los paths históricos con los
actuales, replicando exactamente la lógica del Looker.
