# Dashboard Operativo · Talento Impulsa Consulting

Tablero interno desde el que se gestiona Talento Impulsa: proyectos, clientes, potenciales, pendientes y bitácora en un solo lugar.

**Estado:** Producción · uso interno (acceso restringido con cuenta de Google)
**App:** [msoledadvila-afk.github.io/talento-impulsa-dashboard](https://msoledadvila-afk.github.io/talento-impulsa-dashboard/)

## Qué hace

- Inicio con el resumen del día
- Proyectos, clientes y recursos
- Potenciales y pipeline de consultas, con etapas y prioridad
- Pendientes por área y proyecto, y bitácora de trabajo
- Marketing, reuniones y brainstorming de ideas
- Métricas por período (embudo, variación y evolución) a partir de snapshots de la Central
- Acceso directo al [Hub PCA™](https://msoledadvila-afk.github.io/hub-pca/) y a Presupuestos PCA™

## Métricas (fases 1 y 2)

El módulo **Métricas** muestra cómo evoluciona el embudo por período: alcance → vistas de landing → diagnósticos completados → sesiones → ventas, con la conversión de cada paso, la variación contra el período anterior y un gráfico de línea por métrica. No usa APIs ni tokens, porque el sitio es público en GitHub Pages. La Central arma un snapshot por período y se importa con **Importar snapshot**. También se puede cargar a mano.

- Colección: `metricas`. Hay un documento por período y su id es `desde_hasta`, así que reimportar el mismo período lo reemplaza en vez de duplicarlo.
- Los números son datos medidos. Un campo vacío se guarda como `null` y se muestra como «sin dato», nunca como 0. Las metas del método no van acá.

### Plantilla `metricas_AAAA-MM-DD.md` (para la Central)

`AAAA-MM-DD` es la fecha de cierre del período (`hasta`). Va una línea `clave: valor` por dato, dentro de su sección. **Todas las claves son opcionales:** las que falten quedan «sin dato».

```markdown
# Métricas DD/MM–DD/MM/AAAA · Central
desde: AAAA-MM-DD
hasta: AAAA-MM-DD

## Meta
alcance:
clics:
ctr:
costo:
vistasLanding:

## Search Console
ti.impresiones:
ti.clics:
ti.posicion:
sv.impresiones:
sv.clics:
sv.posicion:
web.busquedas:

## Redes
ig.seguidores:
ig.seguidoresGanados:
ig.seguidoresPerdidos:
ig.alcance:
ig.visualizaciones:
ig.interacciones:
ig.cuentasInteraccion:
ig.piezas:
ig.reelsAlcance:
ig.guardados:
ig.compartidos:
ig.comentarios:
ig.mejorPieza:
linkedin.seguidores:
linkedin.impresiones:

## Embudo
diagnosticosIniciados:
diagnosticosCompletados:
sesiones:
ventas:

## Nota
Qué pasó en el período.

## Decisión
Qué se decidió a partir de estos números.
```

### Diccionario de claves

| Sección | Clave | Qué es | Tipo |
|---|---|---|---|
| Meta | `alcance`, `clics`, `ctr` (%), `costo` ($), `vistasLanding` | Pauta del período | número |
| Search Console | `ti.impresiones`, `ti.clics`, `sv.impresiones`, `sv.clics` | Por sitio (TI y SV) | número |
| Search Console | `ti.posicion`, `sv.posicion` | Posición media. **Menor es mejor**: bajar se marca como mejora | número |
| Search Console | `web.busquedas` | Las 3 búsquedas principales, en una línea | texto |
| Redes | `ig.seguidores`, `ig.seguidoresGanados`, `ig.seguidoresPerdidos` | Seguidores al cierre, ganados y perdidos en el período | número |
| Redes | `ig.alcance`, `ig.visualizaciones`, `ig.interacciones`, `ig.cuentasInteraccion` | Totales del período | número |
| Redes | `ig.piezas` | Piezas publicadas (feed + reels) | número |
| Redes | `ig.reelsAlcance`, `ig.guardados`, `ig.compartidos`, `ig.comentarios` | Totales del período | número |
| Redes | `ig.mejorPieza` | Título corto + alcance, en una línea | texto |
| Redes | `linkedin.seguidores`, `linkedin.impresiones` | Sin conector por ahora: se dejan vacías | número |
| Embudo | `diagnosticosIniciados`, `diagnosticosCompletados`, `sesiones`, `ventas` | Hoja Leads | número |

**Indicadores que calcula el Dashboard** (no se cargan): tasa de interacción IG (interacciones / alcance), alcance por pieza (alcance / piezas), crecimiento neto (ganados − perdidos), CTR orgánico por sitio (clics / impresiones) y costo por diagnóstico (costo / diagnósticos completados, solo si hay diagnósticos). Si falta un dato del cálculo, el indicador queda «sin dato».

**Semáforos** (último período contra el anterior): alcance IG, tasa de interacción IG y diagnósticos completados. Verde si sube, ámbar si queda igual y rojo si baja. Con un solo período no se muestran.

**Decisión aplicada:** cada período tiene un check «Aplicada». Se conserva al reimportar el período mientras el texto de la decisión no cambie.

Reglas:
- Se aceptan números con formato argentino: `1.033` = 1033, `0,98` = 0,98 y `$ 45.000` = 45000. `ctr` va en porcentaje (0,98 = 0,98 %).
- Si no hay dato, se deja vacío o se escribe `—`. No se pone 0 salvo que el valor medido sea 0.
- Las fechas pueden ir como `AAAA-MM-DD` o `DD/MM/AAAA`. Si faltan, se toman del título.
- Una clave desconocida o un valor que no es un número no se guardan: aparecen como aviso en la vista previa, antes de guardar.
- «Exportar CSV» baja todos los períodos con las claves y los indicadores (separador `;`, decimales con coma, listo para Excel).

### Ejemplo con los datos reales al 04/12/2026 (`metricas_2026-11-29.md`)

```markdown
# Métricas 18/11–29/11/2026 · Central
desde: 2026-11-18
hasta: 2026-11-29

## Meta
alcance:
clics:
ctr:
costo:
vistasLanding: 1.033

## Search Console
ti.impresiones:
ti.clics:
sv.impresiones:
sv.clics:

## Redes
ig.seguidores:
ig.alcance:
linkedin.seguidores:
linkedin.impresiones:

## Embudo
diagnosticosIniciados:
diagnosticosCompletados: 0
sesiones:
ventas:

## Nota
Primera pauta de Meta (18 al 29/11): 1.033 vistas de landing y ningún diagnóstico completado. Search Console de los dos sitios, últimos 90 días al 04/12: unas 140 impresiones y 4 clics en total (no se cargan acá porque no corresponden a este período).

## Decisión
```

## Stack

| Capa | Tecnología |
| --- | --- |
| Frontend | HTML + JS vanilla, archivo único |
| Íconos e interacción | Lucide, SortableJS |
| Datos | Firebase Firestore (Compat SDK) |
| Acceso | Firebase Auth con Google, limitado a cuentas autorizadas |
| Hosting | GitHub Pages |

## Seguridad

La `apiKey` de Firebase que aparece en el código es pública por diseño. La protección está en las Reglas de Firestore, que solo permiten cuentas autorizadas con email verificado, y en los dominios autorizados del proyecto. Las capturas de este tablero no se publican porque muestran datos reales.

## Licencia

© 2026 Talento Impulsa Consulting. Todos los derechos reservados. Código visible solo como referencia; no se autoriza su reutilización comercial.

---

**Talento Impulsa Consulting** · [talentoimpulsa.com.ar](https://talentoimpulsa.com.ar)
hola@talentoimpulsa.com.ar · presupuestos@talentoimpulsa.com.ar
