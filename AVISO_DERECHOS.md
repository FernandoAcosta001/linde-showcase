# Aviso de derechos y fuentes

[Linde 1.0.0 · Barbería · Nereo 170–450](README.md)

## Alcance de la publicación

**Código de Linde.** El código fuente se mantiene en un repositorio privado. Este portafolio no contiene el programa ni concede licencia sobre él.

**Aportaciones originales.** © Fernando Acosta. El autor se reserva los derechos sobre sus aportaciones originales, entre ellas la redacción, la selección y organización del material, los criterios de análisis, las anotaciones y el diseño propio de los planos. La presentación pública de estas aportaciones no concede una autorización general para reutilizarlas.

**Material de terceros.** Los datos, la cartografía, los signos distintivos y los demás elementos ajenos conservan sus derechos y condiciones de origen. La reserva anterior se limita a las aportaciones propias. Este aviso no establece una licencia única para el conjunto.

## Información estadística y geográfica

**Fuente · Instituto Nacional de Estadística y Geografía (INEGI).** Los [términos de uso y de libre uso de la información del INEGI](https://www.inegi.org.mx/inegi/terminos.html) contemplan la extracción, adaptación y difusión con reconocimiento de la fuente, conservación de los metadatos y comunicación de las transformaciones. Al reutilizar la información, identifica el producto y su fecha o edición disponible.

| Producto del INEGI | Referencia y tratamiento en el caso |
| --- | --- |
| Directorio Estadístico Nacional de Unidades Económicas (DENUE) | Consulta parcial del 27 de diciembre de 2026, municipio 24028. Edición del directorio desconocida. Filtrado espacial y selección de campos de 21 fichas. Se conservan identificadores, motivos y procedencia. Los intervalos, huellas y recuentos documentan el levantamiento. [Documentación del directorio](https://www.inegi.org.mx/servicios/api_denue.html). |
| Sistema de Clasificación Industrial de América del Norte, México 2023 | Se seleccionó la clase 812110. Su denominación describe una actividad amplia. La comparabilidad se revisó por separado. |
| Marco Geoestadístico, diciembre de 2025 | El recorte municipal usado por Linde identifica el ámbito de la consulta. Se conservaron las claves de 2020 para la población. |
| Censo de Población y Vivienda 2020, Principales resultados por AGEB y manzana urbana, tercera edición | POBTOT al 15 de marzo de 2020. Selección de cinco totales de AGEB y contraste del total de la 3069 con el registro de la manzana 015. La ponderación comercial quedó pendiente. |
| Marco Geoestadístico del Censo 2020, San Luis Potosí | Capas 24a y 24m de AGEB y manzanas. Recorte, transformación de coordenadas, selección de manzanas para delimitar el área, cálculo de centroides y comparación de superficies. |

Los insumos censales utilizados se descargaron el 20 de diciembre de 2026. El [recorte de AGEB](caso-nereo/ageb.json) conserva las referencias de descarga y huellas de los dos archivos fuente. Registra EPSG:6372 como sistema de origen, OGC:CRS84 para el intercambio en longitud y latitud y EPSG:32614 para mediciones. Las fechas de consulta y descarga no actualizan la referencia censal.

La delimitación, la elección de P, los planos, las pistas de nombre, las clasificaciones documentales y las interpretaciones corresponden al ejercicio. El análisis es de autoría independiente y se presenta sin aval institucional.

## Cartografía y resultados de red

**Calles y fondo local** · © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Los datos de OpenStreetMap se ofrecen bajo la Open Database License 1.0 (ODbL). El fondo procede de extractos vectoriales del 20 de diciembre de 2026, seleccionados y simplificados para su representación. También sustentan la referencia del cruce elegido para P.

Se conservan los créditos visibles en las imágenes originales. Este reconocimiento cubre el plano de referencias y las capturas completas o parciales donde aparece el fondo. El plano de control censal se elaboró con las geometrías de INEGI. Las [directrices de atribución de la Fundación OpenStreetMap](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines) distinguen la presentación de imágenes de la distribución de bases de datos. Si se separan las imágenes de este documento, debe conservarse el crédito aplicable y el acceso a la información sobre la licencia. La redistribución de una base derivada de OpenStreetMap tiene condiciones propias de licencia y acceso a los datos. Este portafolio no incorpora el conjunto de calles de la aplicación.

**openrouteservice de HeiGIT.** Linde integra este proveedor. En algunas vistas de Huff aparece el crédito «© openrouteservice by HeiGIT | Data from OpenStreetMap» junto a CC BY-SA 4.0. Es la referencia documentada para resultados del servicio. Nereo registró cero solicitudes a ORS. No se incluyen ajustes, rutas, matrices ni contornos obtenidos de ese servicio. El crédito en pantalla no extiende esa licencia al portafolio.

La documentación del producto remite a los [términos de HeiGIT](https://account.heigit.org/info/tos) y a sus [preguntas frecuentes](https://account.heigit.org/info/faq-and-contact). Se conservan como referencias documentales. No se pudo comprobar el texto vigente de esas páginas al preparar esta publicación.

## Referencias del contraste comercial

Los códigos siguientes permiten leer [establecimientos.csv](caso-nereo/establecimientos.csv), [contraste_externo.csv](caso-nereo/contraste_externo.csv) y [referencias.geojson](caso-nereo/referencias.geojson). Las consultas comerciales corresponden al 27 de diciembre de 2026. Los enlaces que conserva el CSV remiten a fuentes externas de esa fecha y pueden cambiar. La preparación de este portafolio no actualizó los comercios ni comprobó sus accesos en campo.

| Código | Referencia y alcance |
| --- | --- |
| D | DENUE, registro recuperado en la captura parcial. |
| A1 y A2 | AgendaPro y BeautyNailHairSalons. Servicio y variantes del domicilio de La Excelencia. |
| A3 | Lindavia. Categoría de La casa del barbón y referencias de ubicación para el 220 y el frente del 170. |
| A4 y A5 | Directorio de belleza de El Dorado y ficha indexada de Di’Yiem. La página individual no respondió directamente durante el estudio. |
| A6 y A7 | Secretaría de Finanzas de San Luis Potosí y Find Latitude and Longitude. Referencias del número 450 y del conjunto comercial. |
| A8 y A9 | Listado de corte masculino de AgendaPro para La Antigua y ficha de tatuaje en Fresha para La Diabla, respectivamente. |
| A10 y A11 | Sitio de Solvo y FindHealthClinics. Especialidad y domicilio de la clínica. |
| A12 | OpenAlfa. Indicio de ubicación en Capitán Caldera, sin verificación del servicio. |
| A13 y A14 | Fresha y L’Oréal Professionnel. Referencias de salones y contraste de domicilio para una identidad sin correspondencia segura. |
| A15 y A16 | Listados de Fresha. Indicios que requieren conciliar la identidad de Look Company con la grafía del directorio. |

Las fichas contienen nombres comerciales, domicilios, posiciones, identificadores públicos y referencias de trabajo. Las clasificaciones describen la evidencia disponible en ese momento para un servicio específico. No califican la calidad de los negocios ni certifican su actividad actual. La mención de marcas y directorios no implica patrocinio.
