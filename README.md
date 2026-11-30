# Del GPS al dato confiable: gobernanza y curación de datos de Uber Movement en Nueva York

Proyecto de **curaduría y gobernanza de datos** sobre las velocidades horarias que publicó Uber Movement para Nueva York (enero a marzo de 2019). Diseñamos un marco de gobernanza (principios, requerimientos, ciclo de vida, roles y política de tratamiento), aplicamos un **protocolo de curación reproducible en R** y analizamos los datos curados para responder una pregunta concreta:

> **¿Cuándo se frena el tráfico de Nueva York, según los datos de Uber?**

![Velocidad media por hora](figuras/fig1_perfil_horario.png)

## El problema

Uber Movement publicaba la velocidad promedio por calle y por hora, pero solo cuando pasaban suficientes carros de Uber. En la matriz original (98.210 tramos × 1.680 horas = 165 millones de celdas), **el 66,6 % de las celdas está vacío**, y los vacíos vienen codificados como `0`, que se confunde con un carro detenido.

## Resultados principales

| Indicador | Datos crudos | Datos curados |
|---|---|---|
| Tramos × horas | 98.210 × 1.680 | 30.754 × 1.679 |
| Celdas con dato | 55.167.086 | 41.292.890 |
| % faltantes | 66,6 % | 20,0 % |
| Velocidad media | 33,3 km/h | 34,5 km/h |

- Entre semana la ciudad se frena **de 7 a. m. a 6 p. m.**; el punto más lento es a las **5 p. m. (29,1 km/h)**, frente a 45,1 km/h a las 3 a. m.
- Los fines de semana y festivos no hay hora pico en la mañana, y los festivos se comportan como un domingo.
- Los "atípicos" de una regla IQR global eran casi todos **autopistas**, no errores: por eso se marcan por tramo y no se borran.

![Faltantes por hora antes y después de la curación](figuras/fig5_faltantes.png)
![Mapa de calor día × hora](figuras/fig2_mapa_calor.png)

## Protocolo de curación

Implementado en [`protocolo/Protocolo_curaduria_Uber_NYC.Rmd`](protocolo/Protocolo_curaduria_Uber_NYC.Rmd). Los datos originales nunca se modifican.

| Paso | Acción | Resultado |
|---|---|---|
| 1 | Seleccionar tramos con dato en ≥ 50 % de las horas | 30.754 de 98.210 tramos; se conserva el 75 % de las observaciones |
| 2 | Convertir los `0` (sin dato) en `NA` | Los vacíos dejan de contar como velocidad 0 |
| 3 | Velocidades > 65 mph (105 km/h) → `NA` | 737 valores |
| 4 | Reconstruir el calendario y quitar horas sin datos | Se elimina el 10/03/2019 a las 2:00 a. m. (cambio a horario de verano) |
| 5 | Buscar tramos duplicados | 0 |
| 6 | Marcar atípicos dentro de cada tramo (\|z\| > 3), sin borrarlos | 328.031 valores (0,79 %) |
| 7 | Pasar de mph a km/h | — |
| 8 | Variables de calendario: hora, día, festivo, tipo de día, marca de las 7 p. m. | — |

**Limitación:** los tramos conservados son las vías con más tráfico de Uber, algo más rápidas (33,8 km/h) que las excluidas (29,4 km/h). Los resultados describen esas vías, no toda la red ni otros modos de transporte.

## Estructura del repositorio

```
├── protocolo/     Protocolo de curación en R (.Rmd)
├── notebooks/     Exploración y diagnóstico inicial en Python
├── datos_muestra/ Datos curados: tramos, calendario y una muestra de velocidades
├── docs/          Informe final, póster, resultados del protocolo y diccionario de datos
└── figuras/       Gráficas de los datos curados
```

- [Informe final (PDF)](docs/Informe_Final_Uber_NYC.pdf)
- [Póster (PDF)](docs/Poster_Uber_Movement_NYC.pdf)
- [Resultados del protocolo en R (PDF)](docs/Protocolo_resultados_R.pdf)
- [Diccionario de datos y metadatos (Dublin Core)](docs/diccionario_datos.md)

## Cómo reproducirlo

1. Descargar el ZIP de [xinychen/tracebase](https://github.com/xinychen/tracebase) (botón **Code → Download ZIP**) y descomprimirlo.
2. Poner la carpeta `tracebase-main` en la carpeta `protocolo/`, al lado del `.Rmd`.
3. Instalar los paquetes: `install.packages(c("tidyverse", "knitr", "bookdown"))`.
4. Abrir el `.Rmd` en RStudio y darle **Knit**. Se necesitan unos 3 GB de RAM libres; tarda varios minutos.

El protocolo genera la carpeta `datos_curados/` con la matriz completa (`velocidades_curadas_kmh.rds`, ~270 MB) y los dos CSV.

## Gobernanza

- **Marco:** DAMA-DMBOK, principios FAIR y Ley 1581 de 2012 (Colombia).
- **Principios** articulados con los valores de Uber: privacidad desde el diseño, calidad verificable, trazabilidad, datos FAIR, cumplimiento de licencias, equidad y rendición de cuentas.
- **Metadatos:** Dublin Core más diccionario de datos.
- Los detalles (requerimientos, ciclo de vida, roles y política de tratamiento) están en el [informe final](docs/Informe_Final_Uber_NYC.pdf).

## Datos y licencias

- **Fuente:** Uber Movement, © Uber Technologies, Inc. *"Data retrieved from Uber Movement, © 2019 Uber Technologies, Inc., https://movement.uber.com"*, vía el repositorio [tracebase](https://github.com/xinychen/tracebase) de Xinyu Chen.
- **Datos derivados** (`datos_muestra/`): CC BY-NC 4.0, de acuerdo con la licencia no comercial de la fuente.
- **Código:** licencia MIT (ver [LICENSE](LICENSE)).
- Los datos son agregados por tramo y hora: no contienen información personal.

## Autores

Luis Eduardo Cortés y Manuel Esteban Revelo. Proyecto del curso de Curaduría y Gobernanza de Datos, Pontificia Universidad Javeriana (2026).

El código se desarrolló con apoyo de un asistente de inteligencia artificial (Claude, de Anthropic); el diseño del análisis, la ejecución y la verificación de resultados fueron del equipo.

## Referencias

- Chen, X., Zhang, C., Zhao, X.-L., Saunier, N. y Sun, L. (2025). *Forecasting sparse movement speed of urban road networks with nonstationary temporal matrix factorization*. Transportation Science.
- DAMA International (2017). *DAMA-DMBOK: Data Management Body of Knowledge* (2.ª ed.).
- Uber Technologies, Inc. (2019). *Movement: Street speeds*. https://www.uber.com/us/en/newsroom/movement-street-speeds
- Wilkinson, M. D. et al. (2016). The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data*, 3, 160018.
