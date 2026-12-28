# Linde 1.0.0

**Análisis de ubicaciones en San Luis Potosí · Fernando Acosta · `v1.0.0`**

Linde explora la cercanía entre establecimientos, el costo de llegar a ellos y el posible reparto de población ante una apertura. Su cobertura operativa documentada se concentra en San Luis Potosí y su conurbación. **Los resultados son exploratorios. No estiman directamente clientes, ventas ni rentabilidad.**

Este portafolio documenta **Barbería · Nereo 170–450**. El código fuente está en un repositorio privado y no se incluye aquí.

[Funciones](#qué-permite-hacer) · [Caso Nereo](#caso-nereo-rodríguez-barragán) · [Datos](#datos-disponibles) · [Método](#arquitectura-y-método) · [Verificación](#verificación-y-límites) · [Glosario](#glosario-y-créditos)

## Qué permite hacer

| Pregunta práctica | Herramienta de Linde |
| --- | --- |
| ¿Qué queda cerca en línea recta? | El radio delimita el entorno de una sucursal. Voronoi asigna cada zona al establecimiento más cercano. |
| ¿Desde dónde se puede llegar a pie o en auto? | Los contornos aproximan áreas de llegada por tiempo o distancia de red. La unión muestra el alcance conjunto. La cobertura compartida cuenta una sola vez cada traslape. |
| ¿Qué sucursal tiene el menor costo de llegada? | La asignación identifica el menor costo de red por origen. Conserva empates y señala costos pendientes. |
| ¿Cómo se repartiría la población entre las opciones incluidas? | Huff calcula probabilidades por origen. Con datos censales, las pondera y separa población asignada, sin opción e indeterminada. |
| ¿Qué cambiaría con una apertura? | El editor admite dos aperturas simultáneas. El comparador contrasta una propuesta y hasta dos sugerencias por separado con la misma base. |
| ¿Puedo revisar un análisis en otro equipo? | Linde importa paquetes ZIP compatibles de v1 a v7 y recalcula desde las entradas y costos guardados, sin volver a consultar proveedores. |

## Caso Nereo Rodríguez Barragán

> **El levantamiento quedó incompleto.** El 27 de diciembre de 2026 se agotó el presupuesto del ejercicio para consultar el directorio. Linde conservó una captura parcial que no pudo activarse. Sin participantes para la base, el ejercicio se detuvo antes de calcular rutas, probabilidades o escenarios de apertura.

### Territorio y propuesta

¿Cómo cambiaría el reparto de población censal ponderada al abrir una barbería en **P** o en cada ubicación sugerida, bajo supuestos peatonales? El precio objetivo de **200 a 250 MXN por corte** fue contexto comercial. El modelo no incorpora ese precio ni mide disposición de pago.

Antes de consultar la oferta se fijó la **apertura hipotética P** en el cruce de Las Cascadas con la calzada sur de Nereo Rodríguez Barragán y se delimitó un polígono de **40,46 ha**. Sus 30 manzanas abarcan ambos frentes, calles paralelas y la manzana completa de El Dorado. La inclusión se determinó por coordenadas, independientemente del número exterior.

![Plano con P, el centroide y cuatro referencias comerciales del subtramo](assets/nereo/01-plano-referencias.png)

*01 · [Plano de referencias en SVG](assets/nereo/plano-referencias.svg). Sobre el perímetro previo se muestran cuatro fichas de la captura parcial. Cinco registros del 450 comparten coordenadas. Ningún marcador acredita una puerta o un local disponible.*

Cartografía de calles en el plano y las capturas © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL. Límites, población y directorio de INEGI.

![Área de estudio guardada con la referencia a Las Cascadas y cero sucursales](assets/nereo/02-area-guardada.png)

*02 · Proyecto guardado. El nombre del área identifica la hipótesis. P todavía no forma parte de un escenario.*

### Oferta y paginación

Se eligió **SCIAN México 2023, clase 812110**, Salones y clínicas de belleza y peluquerías. Linde consulta la clase por municipio y después filtra los puntos por geometría. Un área pequeña puede requerir muchas páginas. El margen de **0 m** puede omitir sustitutos justo fuera del límite.

![Clase 812110, margen de cero metros y municipio de San Luis Potosí](assets/nereo/03-denue-scian-812110.png)

*03 · Configuración territorial. Solo interviene San Luis Potosí (24028). La clase por sí sola no identifica competidores.*

![Panel de captura parcial con recuento municipal y aviso de conexión](assets/nereo/04-captura-parcial.png)

*04 · Estado tras la interrupción. El panel registra 20 páginas, 2 000 Id únicos, cero duplicados y cero ubicaciones inválidas. El aviso de conexión por sí solo no explica la causa.*

De las **2 000 fichas recuperadas**, 21 quedaron dentro y 1 979 fuera. La última página, del registro 1901 al 2000, todavía aportó **3 interiores y 97 exteriores**. Se desconocen el total municipal y la edición del DENUE consultada.

Las **20 de 20 peticiones** enviadas a INEGI devolvieron datos. Un control local del ejercicio, externo a Linde, bloqueó el intento de solicitar **2001–2100** y su reintento antes del envío. No hubo respuesta de INEGI a ese intento. El aviso genérico no acredita una caída del servicio ni una cuota del proveedor agotada. ORS recibió **0 de 8** peticiones autorizadas.

<details>
<summary>Cómo leer el presupuesto pendiente</summary>

Las 20 solicitudes correspondieron a `BuscarAreaAct`. Linde trabaja con páginas de hasta 100 registros por clase y municipio. Admite un reintento ante errores transitorios. El tope de 20 solicitudes pertenecía al estudio. El panel muestra los acumulados y la interrupción. La causa del bloqueo procede del registro histórico del ejercicio.

**Reanudar consulta** en la misma captura retomaría el intervalo 2001–2100. **Actualizar** iniciaría otra captura desde el primer registro. Si el total municipal de la clase $N$ permanece estable, $N\geq 2\,000$ y no hay errores ni reintentos, quedarían $\lceil (N-2\,000)/100 \rceil + 2$ solicitudes. Se cuentan las páginas con datos, la primera sin filas y la conciliación final con `Cuantificar`.

Harían falta al menos dos peticiones. Un conteo municipal previo sería una petición adicional. El panel no lo ofrece. En total hubo cero solicitudes de conteo. Sin ese total no se puede fijar el presupuesto restante. Los CSV permiten cotejar intervalos, acumulados e Id interiores. Los 2 000 registros municipales individuales no se distribuyen aquí.

</details>

### Qué se pudo clasificar

Se buscaron sustitutos del corte de caballero, incluidos negocios mixtos con evidencia del servicio. El nombre orientó la revisión sin decidirla. No se filtró por precio ni se puntuaron reseñas.

![Lista de sugerencias pendientes y pistas de servicio extraídas del nombre](assets/nereo/05-revision-manual-pistas.png)

*05 · Las 21 fichas están pendientes dentro de Linde. Las pistas de barbería, salón o uñas no confirman ni descartan servicios.*

La **revisión documental externa** identificó 3 comparables, 2 no comparables y 16 pendientes.

<details>
<summary>Seis fichas del DENUE, sus alias y la evidencia por servicio</summary>

| Ficha e Id | Evidencia histórica y límite | Revisión documental |
| --- | --- | --- |
| Barbería Spa La Excelencia · 10983456 | La agenda ofrecía corte en 170 B. Otra ficha indicaba 170, local 2. DENUE indicaba 170. Una identidad, puerta sin confirmar. | Comparable |
| La casa del barbón · 8739114 | Lindavia indicaba barbería en el 220. Sin menú individual verificado. Comparte punto con La Diabla. | Comparable |
| Barbería La Antigua · 11206436 | AgendaPro indexó corte masculino en Agustín Vera 630. Difiere la colonia entre fuentes. | Comparable |
| La Diabla Shop · 7965060 | Fresha identifica La Diabla Tattoo Shop en el 220, local 18, con servicios de tatuaje. | No comparable |
| Clínica de Piojos Solvo · 8767777 | La clínica y FindHealthClinics documentan tratamiento de pediculosis en Francisco de Urdiñola 129. | No comparable |
| Di’Yiem · 11453062 | DENUE registró «BARBER SHOP DI YIEM» en G9, interior 9. El directorio de El Dorado respaldó su presencia. Falta verificar el corte individual. | Pendiente |

</details>

**Proyecto conservado, revisión 4.** Las 21 fichas permanecen pendientes. Una referencia externa sin correspondencia segura quedó fuera. Sigue sin saberse si figura en el directorio completo.

**Copia descartada, revisión 5.** Tras tomar las imágenes se guardaron y recuperaron tres decisiones de competidor comparable y dos de exclusión con sus motivos. Quedaron 16 pendientes y la captura siguió inactiva. Ninguna decisión pasó al original.

### Población representada

Las imágenes se agrupan por tema. La importación censal precedió a la consulta de oferta.

![Cinco AGEB del recorte y una seleccionada en el panel Población 2020](assets/nereo/06-poblacion-ageb-2020.png)

*06 · Importación del Censo 2020 con la política conservadora inicial. Las cinco unidades tienen dato. La cifra incluida describe la muestra, sin asignación a negocios.*

Linde usa el centroide de cada AGEB completa o un punto interior si el centroide queda fuera. Incluye toda la unidad si su punto cae dentro del área o en el borde. Aquí entró **una de cinco AGEB**, la **2402800013069**, con **2 090 residentes**. Las otras cuatro suman **10 113** fuera por punto. No se prorrateó población.

| Indicador | Numerador y denominador |
| --- | --- |
| 100 % con geometría y 100 % con cifra conocida | Superficie cubierta en cada control del panel respecto de las 40,46 ha del área de estudio. |
| 80,21 % de la AGEB | Superficie compartida con el área respecto de las 50,45 ha de la AGEB completa. |
| 17,13 % de la población del recorte | 2 090 personas incluidas de 12 203 con dato en las cinco AGEB. |

![Superposición de la AGEB completa, el polígono y la manzana 015 con el centroide y P](assets/nereo/07-ageb-y-area.png)

*07 · [Control geométrico en SVG](assets/nereo/ageb-y-area.svg). El centroide está a 40,7 m de P en línea recta. La separación no mide el trayecto desde las viviendas.*

El centroide cae en la manzana **2402800013069015** de El Dorado. El registro de **cero residentes** corresponde a esa manzana. El punto representa la AGEB completa sin localizar a sus habitantes. El cero no contradice el total censal ni mide visitantes.

<details>
<summary>Claves, superficies y precisión del control</summary>

INEGI, Censo de Población y Vivienda 2020, Principales resultados por AGEB y manzana urbana, tercera edición. La variable POBTOT se refiere al 15 de marzo de 2020. Las descargas utilizadas datan del 20 de diciembre de 2026. El [contraste de registros](caso-nereo/contraste-publicado-3069.csv) distingue `MZA=000`, total de la AGEB 3069, de `MZA=015`, la manzana. Los números de línea solo localizan las filas de esa edición.

En UTM 14N, la AGEB mide 504 460,55 m² y el área 404 629,24 m². En longitud y latitud, el centroide guardado es `[-101.00379431, 22.15480673]` y P es `[-101.003435, 22.154655]`. La distancia es 40,69836 m con las coordenadas guardadas y 40,69818 m antes de redondear el centroide. Dos unidades aparecen como parciales por el cruce geométrico. Solo la 3069 aporta población. Las manzanas sirvieron para trazar y revisar límites, sin sumar un segundo universo.

</details>

### Hasta dónde llegó la comparación

![Entradas de Huff con Costo desde la red, caminar, tiempo en segundos y cero alternativas](assets/nereo/08-preseleccion-huff.png)

*08 · Se eligieron «Costo desde la red» y «Caminar». No se guardó una corrida. «0/5» cuenta los participantes seleccionados de cinco posibles. No es una calificación ni un resultado.*

Sin sucursales registradas ni captura activa, no hubo base para generar sugerencias. Quedaron sin calcular la población asignada, sin opción e indeterminada, y sin definir el grupo común. No se generó un ZIP de escenarios.

<details>
<summary>Cinco vistas de detalle del estado conservado</summary>

![Ficha de La Excelencia con pistas de barbería y spa, pendiente](assets/nereo/d01-excelencia-ficha.png)

*D1 · La ficha admite una decisión manual. El selector aún indica pendiente.*

![Ficha de La Diabla con la clasificación pendiente](assets/nereo/d02-la-diabla-ficha.png)

*D2 · La Diabla sigue pendiente en la aplicación. La actividad de tatuaje se documentó por separado.*

![Detalle de población con la AGEB 3069 incluida por centroide](assets/nereo/d03-resumen-3069.png)

*D3 · La AGEB está incluida completa aunque la intersección es parcial.*

![Huff al reabrir el proyecto con política conservadora y cero participantes](assets/nereo/d04-huff-sin-alternativas.png)

*D4 · Al reabrir aparece el valor conservador predeterminado. La selección de la imagen 08 no se guardó como corrida.*

![Diálogo de escenarios que solicita comenzar con una corrida de Huff](assets/nereo/d05-escenarios-sin-corrida.png)

*D5 · El diálogo señala el requisito pendiente para guardar una base.*

</details>

Para continuar habría que autorizar la paginación restante, conciliar el total, confirmar comparables y activar la captura completa. Caben **hasta cuatro participantes base** más una apertura por variante. Con cinco participantes base habría que detenerse, sin excluir negocios para cumplir el límite.

Aun con costos válidos, el reparto se reduciría a multiplicar 2 090 por las probabilidades de un único origen. No distinguiría viviendas, cruces ni lados de la avenida. Si quedara sin resolver en una variante, faltaría un origen común para compararla. Otra delimitación requeriría un estudio separado y justificado de antemano. Importar manzanas de forma general requeriría ampliar la versión 1.0.0.

## Datos disponibles

Estos archivos documentan el recorrido. No son un ZIP de escenarios ni permiten ejecutar Linde. Se excluyen los archivos estatales completos, bases, respaldos, registros internos y capturas no seleccionadas.

<details>
<summary>Inventario de los 12 archivos de apoyo y guía de lectura</summary>

| Archivo | Bytes | Para qué sirve |
| --- | ---: | --- |
| [area.geojson](caso-nereo/area.geojson) | 6 647 | Polígono de estudio fijado antes de consultar. |
| [P.geojson](caso-nereo/P.geojson) | 403 | Ubicación hipotética y fundamento de elección. |
| [criterios-previos.json](caso-nereo/criterios-previos.json) | 2 432 | Criterios previos, manzanas, parámetros y huellas del área y P. |
| [establecimientos.csv](caso-nereo/establecimientos.csv) | 12 969 | 21 fichas, procedencia, clasificación documental y motivos. |
| [contraste_externo.csv](caso-nereo/contraste_externo.csv) | 390 | Una referencia externa pendiente de conciliar. |
| [poblacion.csv](caso-nereo/poblacion.csv) | 892 | Cantidades, puntos y selección de las cinco AGEB. |
| [ageb.json](caso-nereo/ageb.json) | 16 278 | Recorte importado con geometrías, POBTOT y metadatos. |
| [paginacion.csv](caso-nereo/paginacion.csv) | 4 642 | Intervalos, tiempos y huellas de las 20 respuestas con datos. |
| [referencias.geojson](caso-nereo/referencias.geojson) | 11 396 | Área, P, centroide, cuatro fichas y tres puntos auxiliares. |
| [manzanas.geojson](caso-nereo/manzanas.geojson) | 90 878 | Geometrías de las 46 manzanas de la AGEB 3069. |
| [rangos-denue.csv](caso-nereo/rangos-denue.csv) | 1 449 | Aporte de cada página e identificadores interiores. |
| [contraste-publicado-3069.csv](caso-nereo/contraste-publicado-3069.csv) | 245 | Dos registros censales para contrastar la unidad y la manzana. |

Conserva como texto las claves, incluidos los ceros iniciales. En la tabla de establecimientos, `estado_en_Linde` describe el proyecto y `clasificacion_documental` recoge la interpretación externa. Las referencias comerciales son históricas. Consulta la [guía de fuentes](AVISO_DERECHOS.md#referencias-del-contraste-comercial) para interpretar sus códigos.

</details>

## Arquitectura y método

Linde funciona localmente en Windows. Sin credenciales permite usar el plano local, trabajar con entradas propias, revisar datos guardados y reproducir paquetes compatibles. Las consultas nuevas al directorio y al servicio de rutas requieren credenciales en el servidor.

```mermaid
flowchart LR
    U["Interfaz local<br/>React · TypeScript · Leaflet"] <--> S["Servicio local<br/>Python · FastAPI"]
    S <--> G["Geometría y modelos<br/>Shapely · pyproj · Huff"]
    S <--> B[("Proyectos y costos<br/>SQLite")]
    S <--> F["Archivos locales<br/>GeoJSON · AGEB · ZIP"]
    S --> D["INEGI · DENUE"]
    S --> O["HeiGIT · openrouteservice"]
```

El **área de estudio** delimita las zonas de proximidad y selecciona población. El **ámbito de oferta** añade el margen elegido y determina qué municipios consultar. ORS construye la **red de viaje** por perfil a partir de OpenStreetMap. Una calle visible no garantiza un cruce transitable.

Las coordenadas GeoJSON se expresan en grados WGS 84, en orden `[longitud, latitud]`. La interfaz pide latitud y longitud. Para medir superficies, separaciones y centroides se usa UTM zona 14 norte (EPSG:32614). El sistema de coordenadas no define la cobertura operativa.

### De la cercanía al reparto

El modelo general distingue tres operaciones. En Nereo el reparto quedó pendiente.

**Proximidad.** Para cada posición $s_j$, la zona de Voronoi contiene los puntos $x$ del área $D$ cuya distancia en línea recta a esa posición es mínima.

```math
V_j=\{x\in D\mid \lVert x-s_j\rVert_2\leq\lVert x-s_k\rVert_2\ \forall k\}
```

Se respetan huecos y componentes separados. Los establecimientos coincidentes comparten zona sin perder identidad.

**Huff.** Para el origen $i$, $E_i$ reúne las opciones comerciales que cumplen el corte opcional. Se compara el costo original $c_{ij}$ en segundos o metros de red con el límite inclusivo, antes del piso. Con costos utilizables y $E_i$ no vacío, se normalizan las utilidades en logaritmos.

```math
\begin{aligned}
\ell_{ij} &= \alpha\ln A_j-\beta\ln\bigl(\max(c_{ij},\epsilon)\bigr),\\
m_i &= \max_{k\in E_i}\ell_{ik},\\
P_{ij} &= \frac{\exp(\ell_{ij}-m_i)}
{\sum_{k\in E_i}\exp(\ell_{ik}-m_i)},\qquad j\in E_i.
\end{aligned}
```

$A_j$ es el atractivo relativo positivo. Los exponentes $\alpha$ y $\beta$ ponderan atractivo y costo. El piso positivo $\epsilon$ evita dividir entre cero y conserva la unidad del costo. Restar el máximo estabiliza el cálculo. Si falta un costo que podría afectar el reparto, la fila queda incompleta. Sin alternativas elegibles no se normaliza.

**Población ponderada.** El conjunto $R$ reúne orígenes con cifra conocida y reparto válido. La cantidad modelada para el establecimiento $j$ es

```math
Q_j=\sum_{i\in R}D_i P_{ij}
```

$D_i$ es la población del origen y $P_{ij}$ la probabilidad condicional de elegir $j$, cero ante una exclusión conocida. La conciliación distingue asignación, falta de opciones e indeterminación. Se comparan solo los orígenes resueltos en todos los escenarios disponibles, incluidos los casos sin opción. Se conservan sus cantidades sin extrapolarlas al resto.

<details>
<summary>Parámetros, acceso y límites de la versión</summary>

| Control | Alcance documentado |
| --- | --- |
| Territorio y catálogo | Partes de 12 municipios. Las 1 086 clases del catálogo SCIAN México 2023 describen actividades. La cobertura geográfica sigue siendo local. |
| Población | El índice de 572 claves comprueba recortes de AGEB urbanas de 2020. El usuario aporta la población. Hasta 106 unidades y 4 MiB por recorte. |
| Costos | Hasta 5 orígenes manuales o 106 censales y 5 destinos. La matriz mide hacia el establecimiento. La longitud de la ruta reportada puede diferir del camino más corto. |
| Consumo | Hasta 10 clases por consulta DENUE. En ORS, Linde limita los intentos compartidos a 16 por minuto y 60 en 24 horas por base de datos. Las cuotas de la cuenta se aplican aparte. |
| Supuestos previstos en Nereo | Caminar, tiempo en segundos, atractivo 1, α = 1, β = 2, ε = 0,01 s y sin corte. El piso es numérico y no estima acceso. |
| Sugerencias | La búsqueda local suma la población conocida de los puntos dentro del radio y prioriza esa cantidad y la diversidad espacial. Para Nereo se previeron 500 m de radio geométrico y 250 m de separación. El algoritmo puede generar de cero a dos sugerencias. |
| Aperturas | En el comparador, las variantes son base + P, base + S1 o base + S2. Los tres puntos nunca comparten denominador. |

El ajuste busca la red hasta 60 m y avisa desde 20 m. La concordancia entre el ajuste y el extremo de la matriz admite 3 m. La política **Conservadora** retiene un par con aviso en cualquiera de los extremos. **Costo desde la red**, opcional para AGEB importadas, admite un origen ajustado con aviso si el tramo es válido. Mantiene la restricción del destino y los casos sin ajuste siguen pendientes.

Ninguna política acredita acceso físico. El tramo entre ajustes deja sin medir la conexión desde las viviendas y la entrada al establecimiento. Con un corte de tiempo se podría sobreestimar la población que lo cumple.

</details>

## Verificación y límites

Esta presentación se basa en la documentación de entrega y los archivos del caso. No se repitieron pruebas ni se auditó el código.

<details>
<summary>Controles de ingeniería previos a la versión, independientes de Nereo</summary>

- La aceptación técnica con servicios reales registró 17 de 19 orígenes comunes a la base y dos aperturas independientes. Una sugerencia quedó retenida.
- La restauración en Windows recuperó dos proyectos. Se recalcularon tres escenarios de un ZIP v7 sin diferencias numéricas observadas.

</details>

La oferta puede estar incompleta. Los costos no incorporan tráfico en vivo y requieren revisar barreras y accesos. La población de 2020 incluye a todas las edades. Se desconocen la afluencia y el poder adquisitivo. Siguen pendientes la calibración por giro, la importación general de manzanas, la extensión territorial y la evaluación de matrices mayores.

## Glosario y créditos

- **AGEB** · Área geoestadística básica. En este ejercicio se usan unidades urbanas.
- **POBTOT** · Población total residente en la fecha de referencia censal.
- **SCIAN** · Sistema de Clasificación Industrial de América del Norte.
- **DENUE** · Directorio Estadístico Nacional de Unidades Económicas del INEGI.
- **ORS** · openrouteservice, servicio de cálculo sobre la red de transporte.
- **Grupo común** · Orígenes de cantidad conocida y estado resuelto en todos los escenarios comparados.

Fernando Acosta · Datos de INEGI · Cartografía © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · Integración con openrouteservice de HeiGIT. [Aviso de derechos y fuentes](AVISO_DERECHOS.md).

**Contenido**

- `README.md` y `AVISO_DERECHOS.md` · Presentación, método, fuentes y condiciones.
- `caso-nereo/` · 12 archivos de apoyo.
- `assets/nereo/` · 8 imágenes principales, 5 vistas complementarias y 2 planos vectoriales.
