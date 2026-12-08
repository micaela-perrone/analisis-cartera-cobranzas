# Cartera y Cobranzas: Priorización por Pérdida Esperada

**Finanzas · Excel · Tableau**

Análisis de la cartera de tarjetas de crédito de un banco para decidir a quién contactar primero en la gestión de cobranza. Compara el criterio tradicional, que prioriza a los clientes con atraso, con uno basado en la pérdida esperada, que combina la probabilidad de que el cliente no pague con el saldo que adeuda. El dashboard incluye un simulador para elegir la cantidad de contactos y ver cuánto cubre cada criterio.

![Dashboard](dashboard/01-dashboard.png)

## Ver el proyecto

- **Dashboard interactivo:** [abrir en Tableau Public](https://public.tableau.com/views/Priorizacindecobranzasporprdidaesperada/Dashboard)
- **Resumen ejecutivo:** [cartera-cobranzas-resumen-ejecutivo.pdf](docs/cartera-cobranzas-resumen-ejecutivo.pdf)
- **Libro de Excel con el análisis:** [cartera-tarjetas-limpia.xlsx](data/cartera-tarjetas-limpia.xlsx)

## Pregunta de decisión

Con un equipo de cobranza limitado, ¿a quién contactar primero para proteger el mayor monto posible?

## Síntesis del caso

| | |
|---|---|
| **Problema** | La cobranza suele priorizar por atraso: primero el que más tiempo lleva sin pagar. Pero casi la mitad de los clientes que dejan de pagar estaban al día el mes anterior, y ese criterio no los ve. |
| **KPI y línea base** | Tasa de incumplimiento de 22,1% en octubre de 2005 (6.636 de 30.000 clientes). Saldo en riesgo de NT$ 1.537,4 millones y pérdida esperada de NT$ 341,5 millones. |
| **Hallazgo** | El 48,3% de los incumplidores (3.207) estaba al día en septiembre. El historial de pagos es la señal que más ayuda a encontrarlos: los clientes al día con atrasos en los meses anteriores incumplen más (26,9%) que los que tienen un mes de atraso por primera vez (25,1%). |
| **Recomendación** | Si el objetivo es recuperar monto, ordenar los contactos por pérdida esperada en lugar de por atraso, con dos circuitos: cobranza para los clientes atrasados y gestión preventiva para los clientes al día con riesgo alto. Validarlo con un período nuevo antes de aplicarlo. |
| **Impacto estimado** | Con los mismos 6.818 contactos, la lista por pérdida esperada cubre el 78,8% del saldo impago (NT$ 253,9 millones) contra el 54,6% de la lista tradicional (NT$ 175,8 millones): NT$ 78 millones más, un 44% más. A cambio, encuentra 2.304 incumplidores en lugar de 3.429. Es una estimación sobre datos históricos: la propuesta no se implementó en una operación real. |

## Hallazgos principales

1. **A más atraso, más incumplimiento, pero la mitad de los incumplidores estaba al día.** La tasa de incumplimiento sube de 13,8% entre los clientes al día a 33,9% con un mes de atraso, 69,1% con dos y 71,9% con tres o más. Sin embargo, 3.207 de los 6.636 incumplidores (48,3%) estaban al día en septiembre.
2. **El uso del límite avisa poco.** Entre los clientes al día, los que tienen la tarjeta usada al 90% o más incumplen 16,3%, contra 13,0% de los que usan menos del 30%. Los clientes al día sin saldo incumplen 20,2%, más que cualquier otro grupo al día. Hipótesis a validar: podrían haber dejado de usar la tarjeta por dificultades o por cambiarse a otro banco.
3. **El historial de pagos es una señal fuerte.** Entre los clientes al día, los que tuvieron algún atraso entre abril y agosto incumplen 26,9%, más del doble que los que no tuvieron atrasos (11,7%). Son 3.251 clientes y explican 873 de los 3.207 incumplidores al día (27%).
4. **El historial cambia el orden de prioridad.** Combinando atraso de septiembre e historial quedan siete segmentos, con tasas que van de 11,7% a 71,9%. Un cliente que figura al día pero se atrasó antes (26,9%) es más riesgoso que uno con un mes de atraso por primera vez (25,1%). A partir de los dos meses de atraso con historial, el riesgo deja de subir: unos 7 de cada 10 no pagan (71,7% y 71,9%).

![Mapa de calor por segmento](dashboard/02-segmentos.png)

5. **La pérdida esperada prioriza a los clientes que más deben y más riesgo tienen.** Con la misma cantidad de contactos, la lista por pérdida esperada cubre NT$ 78 millones más de saldo impago. Encuentra menos incumplidores porque se concentra en los que tienen deudas más grandes: en promedio, cada incumplidor que encuentra debe NT$ 110.000, contra NT$ 51.000 en la lista tradicional.
6. **La ventaja se mantiene con menos contactos.** Con 3.000 contactos, la lista por pérdida esperada cubre el 59,0% del saldo impago contra el 42,7% de la tradicional. El simulador del dashboard permite probar cualquier cantidad entre 1.000 y 15.000.

![Comparación de listas con el simulador](dashboard/03-comparacion.png)

## Propuesta

La lista correcta depende del objetivo del área de cobranza:

- **Para recuperar el mayor monto posible:** ordenar por pérdida esperada. Con el mismo esfuerzo cubre el 78,8% del saldo impago.
- **Para frenar a la mayor cantidad de clientes antes de que su deuda crezca:** la lista tradicional encuentra más incumplidores (51,7% contra 34,7%).

La lista por pérdida esperada incluye clientes que todavía están al día. A ellos no se los cobra: se hace **gestión preventiva** antes del vencimiento, por ejemplo un recordatorio, la oferta de un plan de pagos o el débito automático, por canales de menor costo. Los clientes atrasados siguen en el circuito de cobranza.

Antes de aplicarla, conviene validar las probabilidades con los resultados de un período nuevo y estimar con el área qué parte del saldo se recupera efectivamente cuando un cliente no paga.

## El dashboard

- **Indicadores principales:** clientes, incumplidores, tasa de incumplimiento, saldo en riesgo y pérdida esperada.
- **Barras apiladas por tramo de atraso:** pagadores e incumplidores de cada tramo, con la cantidad de incumplidores y la tasa.
- **Mapa de calor:** tasa de incumplimiento según atraso en septiembre e historial de pagos, con una escala de color de menor a mayor riesgo.
- **Simulador:** el usuario elige la cantidad de contactos y la comparación entre las dos listas se recalcula, incluido el título, que informa cuánto saldo extra cubre la pérdida esperada.
- **Filtro entre gráficos:** un clic en un tramo de atraso filtra el mapa de calor.
- **Descripciones emergentes** con clientes, incumplidores, tasa y montos de cada grupo.

## Metodología

- **Tasa de incumplimiento.** Proporción de clientes que no pagaron en octubre de 2005. Acá sí corresponde hablar de tasa, porque se mide sobre un período definido.
- **Tramos de atraso.** Según el estado de pago de septiembre: al día, 1 mes, 2 meses, 3 meses o más.
- **Historial de pagos.** Cliente con atraso previo: tuvo al menos un mes con atraso entre abril y agosto.
- **Uso del límite.** Saldo facturado en septiembre dividido por el límite de crédito, agrupado en cinco tramos.
- **Probabilidad de incumplimiento.** Cada cliente recibe la tasa histórica de su segmento (tramo de atraso × historial de pagos). El uso del límite se dejó afuera porque aportaba poco y multiplicaba los segmentos.
- **Pérdida esperada.** Probabilidad de incumplimiento × saldo facturado en septiembre. Los saldos negativos (saldo a favor) se cuentan como 0.
- **Orden de cada lista.** La lista tradicional ordena por meses de atraso y, dentro del mismo atraso, por saldo. La lista por pérdida esperada ordena de mayor a menor pérdida esperada.
- **Comparación de listas.** Las dos listas toman la misma cantidad de contactos. El valor inicial es 6.818, que son todos los clientes con atraso en septiembre (lo que haría hoy el equipo de cobranza).

## Supuestos sobre los datos

- La documentación de la base no explica todos los códigos de estado de pago. Se tomó: -2 = no usó la tarjeta, -1 = pagó el total, 0 = pagó el mínimo, 1 o más = meses de atraso.
- La base no tiene columna `PAY_1`: la columna `PAY_0` corresponde a septiembre.
- Los códigos no documentados de educación (0, 5 y 6) y estado civil (0) no afectan el análisis: esas variables no se usaron.

## Límites del análisis

- Las probabilidades se calcularon con los mismos datos de octubre que se usaron para evaluar las listas. Eso hace que el resultado se vea mejor de lo que daría en la práctica: hay que validarlo con un período nuevo.
- Se supone que, si el cliente no paga, se pierde todo el saldo. En la realidad el banco recupera una parte, pero la base no dice cuánto.
- El saldo facturado en septiembre se usa como aproximación del monto en riesgo.
- Dentro de cada segmento todos los clientes tienen la misma probabilidad. En el grupo más grande (19.931 clientes al día sin atrasos previos) el orden de prioridad lo define solo el saldo.
- Los datos muestran asociaciones, no causas.

## Datos

| | |
|---|---|
| **Fuente** | Default of Credit Card Clients, repositorio de Machine Learning de la Universidad de California en Irvine (UCI). Licencia CC BY 4.0 |
| **Empresa** | Banco emisor de tarjetas de crédito (anonimizado) |
| **País** | Taiwán. Montos en dólares taiwaneses (NT$) |
| **Tipo de datos** | Reales, anonimizados |
| **Volumen** | 30.000 clientes, 25 variables |
| **Alcance** | Facturación, pagos y atrasos de abril a septiembre de 2005; incumplimiento en octubre de 2005 |
| **Contexto** | Proyecto propio de portfolio. Las preguntas de negocio, los segmentos, el cálculo de pérdida esperada y los criterios de comparación son de elaboración propia. |

## Estructura del repositorio

```
analisis-cartera-cobranzas
├── README.md
├── data
│   ├── cartera-tarjetas-original.xls     # datos tal como se descargaron
│   └── cartera-tarjetas-limpia.xlsx      # datos con columnas calculadas y hojas de análisis
├── dashboard
│   ├── dashboard-cartera-cobranzas.twbx  # libro de Tableau
│   ├── 01-dashboard.png                  # dashboard completo
│   ├── 02-segmentos.png                  # mapa de calor por segmento
│   ├── 03-comparacion.png                # comparación de las dos listas con el simulador
│   └── 04-excel-comparacion.png          # hoja Comparación del Excel
└── docs
    └── cartera-cobranzas-resumen-ejecutivo.pdf
```

**Hojas del libro de Excel:** Clientes (datos y columnas calculadas), Indicadores, Tramos, Cruce, Historial de pagos, Segmentos y Comparación. Cada hoja de análisis abre con la pregunta, el hallazgo y qué implica.

![Hoja Comparación del Excel](dashboard/04-excel-comparacion.png)

## Herramientas

**Excel**

| Fórmula | Para qué se usó |
|---|---|
| **SI** | Armar los tramos de atraso y de uso del límite, la marca de historial y las dos listas de contactos. |
| **CONTAR.SI** | Contar clientes por tramo y verificar que cada agrupación sume 30.000. |
| **CONTAR.SI.CONJUNTO** | Contar los incumplidores que encuentra cada lista (dos condiciones a la vez) y controlar el orden de la lista tradicional. |
| **SUMAR.SI** y **SUMAR.SI.CONJUNTO** | Sumar el saldo en riesgo y el saldo impago que cubre cada lista. |
| **BUSCARV** | Asignar a cada cliente la probabilidad de incumplimiento de su segmento. |
| **MAX** | Contar como 0 los saldos a favor y los clientes al día al ordenar las listas. |
| **JERARQUIA.EQV** | Asignar a cada cliente su puesto en cada lista: por pérdida esperada y por atraso y saldo. |
| **&** | Unir tramo de atraso e historial en una sola columna de segmento. |

Otras herramientas de Excel: tablas dinámicas con cuenta, suma y promedio, y filtros de tabla dinámica.

**Tableau Public**
- **Parámetro** para la cantidad de contactos, conectado a los cálculos de la comparación.
- **Campos calculados** con `AVG`, `SUM` e `IF` para la tasa de incumplimiento, el saldo en riesgo, la pérdida esperada y los indicadores de comparación.
- **Título dinámico** que se arma con el valor del parámetro y los resultados del simulador.
- **Acción de filtro** entre el gráfico de atraso y el mapa de calor.
- **Paleta de color personalizada** para el mapa de calor y etiquetas en dos colores según el fondo de cada casillero.
- **Diseño:** tarjetas de indicadores, recuadros con esquinas redondeadas, títulos que enuncian el hallazgo y color de acento solo en los datos que sostienen cada conclusión.

## Autora

**Micaela Perrone** · Data & BI Analyst
[LinkedIn](https://www.linkedin.com/in/micaela-perrone)
