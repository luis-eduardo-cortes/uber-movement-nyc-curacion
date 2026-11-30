# Diccionario de datos y metadatos

## Ficha de metadatos (Dublin Core)

| Elemento | Valor |
|---|---|
| Título | Velocidades horarias curadas por tramo vial – Nueva York, enero a marzo de 2019 |
| Creador | Luis Eduardo Cortés y Manuel Esteban Revelo, a partir de datos de Uber Movement (Uber Technologies, Inc.) procesados por Xinyu Chen |
| Tema | Movilidad urbana, tráfico, velocidad vial, series de tiempo, curaduría de datos |
| Descripción | Velocidad promedio por hora en 30.754 tramos viales de Nueva York con al menos 50 % de horas con dato, en km/h, con faltantes como NA |
| Fecha | 2019-01-01 00:00 a 2019-03-11 23:00 (hora local de Nueva York) |
| Cobertura | Red vial de la ciudad de Nueva York, EE. UU. (OpenStreetMap) |
| Tipo | Dataset |
| Formato | CSV (muestra en este repositorio); RDS (matriz completa, se genera con el protocolo) |
| Fuente | https://github.com/xinychen/tracebase · https://movement.uber.com (fuera de línea desde 2023) |
| Idioma | Español (nombres de variables y documentación) |
| Relación | Generado con `protocolo/Protocolo_curaduria_Uber_NYC.Rmd` |
| Derechos | CC BY-NC 4.0: uso no comercial con atribución a Uber Movement |

## `datos_muestra/tramos_curados.csv`

Una fila por tramo vial curado (30.754 filas).

| Variable | Descripción | Tipo | Dominio |
|---|---|---|---|
| `id_tramo` | Posición del tramo en la matriz original (fila de `road.csv`) | Entero | 1 – 98.210 |
| `osm_way_id` | Identificador de la vía en OpenStreetMap | Entero largo | IDs de OSM |
| `osm_start_node_id` | Nodo de OpenStreetMap donde empieza el tramo | Entero largo | IDs de OSM |
| `osm_end_node_id` | Nodo de OpenStreetMap donde termina el tramo | Entero largo | IDs de OSM |
| `tasa_obs` | Proporción de horas con dato después de la curación | Decimal | 0,5 – 1 |
| `media_kmh` | Velocidad media del tramo | Decimal | km/h |
| `sd_kmh` | Desviación estándar de la velocidad del tramo | Decimal | km/h |
| `n_atipicos` | Número de valores con \|z\| > 3 respecto a la media del tramo (marcados, no borrados) | Entero | 0 o más |

## `datos_muestra/calendario_curado.csv`

Una fila por hora (1.679 filas).

| Variable | Descripción | Tipo | Dominio |
|---|---|---|---|
| `fecha_hora` | Fecha y hora local de Nueva York | Fecha-hora | 2019-01-01 00:00 – 2019-03-11 23:00 |
| `fecha` | Fecha | Fecha | 2019-01-01 – 2019-03-11 |
| `hora` | Hora del día | Entero | 0 – 23 |
| `dia_semana` | Día de la semana | Categoría | Lun – Dom |
| `festivo` | Festivo federal de EE. UU. (1 ene, 21 ene, 18 feb) | Lógico | TRUE / FALSE |
| `hora_baja_cobertura` | Marca la hora de las 7 p. m., con caída de cobertura sin explicación de tráfico | Lógico | TRUE / FALSE |
| `vel_media_kmh` | Velocidad media de todos los tramos con dato en esa hora | Decimal | km/h |
| `pct_cobertura` | Porcentaje de tramos con dato en esa hora | Decimal | 0 – 100 |
| `tipo_dia` | Entre semana, o fin de semana o festivo | Categoría | 2 niveles |

## `datos_muestra/velocidades_muestra.csv`

Serie completa de 30 tramos curados escogidos al azar (semilla 42), en formato largo (50.370 filas). Es una muestra de la matriz curada completa (`velocidades_curadas_kmh.rds`, ~270 MB), que no se sube al repositorio y se regenera con el protocolo.

| Variable | Descripción | Tipo | Dominio |
|---|---|---|---|
| `id_tramo` | Tramo vial (se une con `tramos_curados.csv`) | Entero | 1 – 98.210 |
| `fecha_hora` | Fecha y hora local de Nueva York | Fecha-hora | 2019-01-01 – 2019-03-11 |
| `velocidad_kmh` | Velocidad promedio del tramo en esa hora | Decimal | 0,4 – 104,6 km/h; `NA` = sin dato |
