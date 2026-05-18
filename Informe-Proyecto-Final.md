<html>
<body>
<!--StartFragment--><h1 data-start="0" data-end="17" data-section-id="1cnjyz6">1. Introducción</h1>
<p data-start="19" data-end="482">En la actualidad, el análisis de datos se ha convertido en una herramienta fundamental para la toma de decisiones en diferentes áreas, especialmente en el ámbito educativo. Las instituciones académicas generan grandes volúmenes de información relacionados con estudiantes, calificaciones, asistencia y rendimiento académico, los cuales pueden ser aprovechados mediante técnicas de análisis de datos para identificar patrones, tendencias y oportunidades de mejora.</p>
<p data-start="484" data-end="886">El presente proyecto tiene como finalidad desarrollar un análisis académico de estudiantes universitarios utilizando herramientas de ciencia de datos y análisis estadístico en Python. Para ello, se emplearon dos fuentes de datos diferentes: un archivo CSV que contiene información general de estudiantes y una base de datos SQLite con registros académicos relacionados con materias, notas y asistencia.</p>
<p data-start="888" data-end="1303">El proyecto busca demostrar la integración de múltiples fuentes de información mediante el uso de la librería Pandas, así como la aplicación de consultas SQL y visualizaciones gráficas para interpretar los datos obtenidos. Además, se pretende evidenciar cómo las herramientas tecnológicas actuales permiten automatizar procesos de análisis y generar información útil para la comprensión del rendimiento estudiantil.</p>
<p data-start="1305" data-end="1579">A través de este trabajo se desarrolló un flujo completo de análisis de datos que incluye generación de datasets, carga de información, integración de datos, consultas SQL, análisis exploratorio y visualización de resultados utilizando JupyterLab como entorno de desarrollo.</p>
<hr data-start="1581" data-end="1584">
<h1 data-start="1586" data-end="1604" data-section-id="vpdjdp">2. Marco teórico</h1>
<h2 data-start="1606" data-end="1615" data-section-id="19h9fqp">Python</h2>
<p data-start="1617" data-end="1986"><span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">Python</span></span> es uno de los lenguajes de programación más utilizados en el área de ciencia de datos, análisis estadístico e inteligencia artificial debido a su facilidad de uso, versatilidad y gran cantidad de librerías especializadas. Su sintaxis sencilla permite desarrollar proyectos de análisis de información de forma eficiente y escalable.</p>
<p data-start="1988" data-end="2166">En este proyecto, Python fue utilizado como lenguaje principal para la generación de datos, conexión a bases de datos, procesamiento de información y creación de visualizaciones.</p>
<hr data-start="2168" data-end="2171">
<h2 data-start="2173" data-end="2182" data-section-id="19mpg18">Pandas</h2>
<p data-start="2184" data-end="2497"><span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">pandas</span></span> es una librería especializada en manipulación y análisis de datos estructurados. Permite trabajar con estructuras tipo DataFrame, facilitando operaciones como limpieza, transformación, agrupamiento, unión y análisis estadístico de datasets provenientes de diferentes fuentes.</p>
<p data-start="2499" data-end="2546">Dentro del proyecto, Pandas fue utilizado para:</p>
<ul data-start="2548" data-end="2724">
<li data-start="2548" data-end="2570" data-section-id="1s2i073">
Cargar archivos CSV.
</li>
<li data-start="2571" data-end="2607" data-section-id="1prmv2u">
Consumir información desde SQLite.
</li>
<li data-start="2608" data-end="2661" data-section-id="io10q2">
Integrar datasets mediante relaciones entre tablas.
</li>
<li data-start="2662" data-end="2695" data-section-id="ipa7ol">
Realizar análisis estadísticos.
</li>
<li data-start="2696" data-end="2724" data-section-id="11wczfu">
Exportar datasets finales.
</li>
</ul>
<hr data-start="2726" data-end="2729">
<h2 data-start="2731" data-end="2740" data-section-id="183q9yr">SQLite</h2>
<p data-start="2742" data-end="3041"><span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">SQLite</span></span> es un sistema de gestión de bases de datos relacional ligero y de código abierto. A diferencia de otros motores de bases de datos, SQLite funciona mediante un único archivo local, lo que facilita su implementación en proyectos académicos y de análisis de datos.</p>
<p data-start="3043" data-end="3273">SQLite permite ejecutar consultas SQL reales para filtrar, agrupar y analizar información almacenada estructuradamente. En este proyecto se utilizó para almacenar registros académicos relacionados con materias, notas y asistencia.</p>
<hr data-start="3275" data-end="3278">
<h2 data-start="3280" data-end="3286" data-section-id="1hryx0r">SQL</h2>
<p data-start="3288" data-end="3540">SQL (Structured Query Language) es un lenguaje estándar utilizado para gestionar y consultar bases de datos relacionales. Mediante SQL es posible realizar consultas, agrupamientos, filtros y cálculos estadísticos sobre grandes volúmenes de información.</p>
<p data-start="3542" data-end="3591">En este proyecto se emplearon consultas SQL para:</p>
<ul data-start="3593" data-end="3738">
<li data-start="3593" data-end="3625" data-section-id="n1fg95">
Consultar registros completos.
</li>
<li data-start="3626" data-end="3659" data-section-id="83kkhr">
Calcular promedios por materia.
</li>
<li data-start="3660" data-end="3694" data-section-id="18pugj1">
Obtener estadísticas académicas.
</li>
<li data-start="3695" data-end="3738" data-section-id="sgsjus">
Filtrar estudiantes según su rendimiento.
</li>
</ul>
<hr data-start="3740" data-end="3743">
<h2 data-start="3745" data-end="3758" data-section-id="yy05el">Matplotlib</h2>
<p data-start="3760" data-end="3976"><span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">Matplotlib</span></span> es una librería gráfica utilizada para la creación de visualizaciones en Python. Permite generar gráficos estadísticos como barras, líneas, histogramas y diagramas de dispersión.</p>
<p data-start="3978" data-end="4141">Las visualizaciones generadas en este proyecto permitieron interpretar de forma visual los resultados académicos y comprender mejor el comportamiento de los datos.</p>
<hr data-start="4143" data-end="4146">
<h2 data-start="4148" data-end="4161" data-section-id="t9t59b">JupyterLab</h2>
<p data-start="4163" data-end="4387"><span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">JupyterLab</span></span> es un entorno interactivo utilizado ampliamente en proyectos de ciencia de datos. Permite combinar código, texto, resultados y visualizaciones dentro de un mismo documento tipo notebook.</p>
<p data-start="4389" data-end="4487">El notebook desarrollado permitió documentar paso a paso el flujo completo del análisis realizado.</p>
<hr data-start="4489" data-end="4492">
<h2 data-start="4494" data-end="4503" data-section-id="wcxajk">GitHub</h2>
<p data-start="4505" data-end="4744"><span class="" data-state="closed"><a target="_blank" class="decorated-link" rel="noopener" href="https://github.com?utm_source=chatgpt.com">GitHub</a></span> es una plataforma de control de versiones y almacenamiento de proyectos de software. Su uso permite organizar archivos, compartir proyectos y documentar procesos técnicos mediante repositorios y Wikis.</p>
<p data-start="4746" data-end="4870">En este proyecto GitHub fue utilizado para almacenar el código fuente, datasets, consultas SQL y documentación del proyecto.</p>
<hr data-start="4872" data-end="4875">
<h1 data-start="4877" data-end="4911" data-section-id="10ocwmd">3. Descripción del dataset usado</h1>
<p data-start="4913" data-end="5114">Para el desarrollo del proyecto se utilizaron dos datasets provenientes de diferentes fuentes de información, con el objetivo de integrar datos estructurados mediante herramientas de análisis de datos.</p>
<h2 data-start="5116" data-end="5130" data-section-id="1z0vpm9">Dataset CSV</h2>
<p data-start="5132" data-end="5373">El primer dataset corresponde a un archivo CSV denominado <code data-start="5190" data-end="5207">estudiantes.csv</code>, el cual contiene información general de estudiantes universitarios. Este dataset fue generado artificialmente mediante Python y contiene un total de 5000 registros.</p>
<p data-start="5375" data-end="5406">Las columnas utilizadas fueron:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Campo | Descripción
-- | --
id_estudiante | Identificador único del estudiante
nombre | Nombre completo del estudiante
carrera | Carrera universitaria
edad | Edad del estudiante
genero | Género del estudiante
semestre | Semestre académico actual

</div></div>
<p data-start="6379" data-end="6525">Este dataset permitió realizar análisis académicos y establecer relaciones entre el rendimiento estudiantil y variables como asistencia y carrera.</p>
<hr data-start="6527" data-end="6530">
<h1 data-start="6532" data-end="6587" data-section-id="q00x7p">4. Descripción de los pasos realizados en el proyecto</h1>
<p data-start="6589" data-end="6687">El desarrollo del proyecto se realizó siguiendo una metodología estructurada de análisis de datos.</p>
<h2 data-start="6689" data-end="6718" data-section-id="1do1nzl">Generación del dataset CSV</h2>
<p data-start="6720" data-end="6955">Inicialmente se desarrolló un script en Python para generar un archivo CSV con 5000 registros de estudiantes. Para ello se utilizaron estructuras de datos y funciones aleatorias que permitieron construir información académica simulada.</p>
<hr data-start="6957" data-end="6960">
<h2 data-start="6962" data-end="7000" data-section-id="35f2x0">Creación de la base de datos SQLite</h2>
<p data-start="7002" data-end="7243">Posteriormente, se creó una base de datos SQLite denominada <code data-start="7062" data-end="7078">universidad.db</code>. Mediante Python y Pandas se generaron 5000 registros académicos correspondientes a notas, materias y asistencia, los cuales fueron almacenados en la tabla <code data-start="7235" data-end="7242">notas</code>.</p>
<hr data-start="7245" data-end="7248">
<h2 data-start="7250" data-end="7283" data-section-id="1y8nxv1">Carga de datos mediante Pandas</h2>
<p data-start="7285" data-end="7362">Los dos datasets fueron cargados en JupyterLab utilizando la librería Pandas:</p>
<ul data-start="7364" data-end="7470">
<li data-start="7364" data-end="7411" data-section-id="1dsihr5">
<code data-start="7366" data-end="7381">pd.read_csv()</code> para consumir el archivo CSV.
</li>
<li data-start="7412" data-end="7470" data-section-id="17qfltd">
<code data-start="7414" data-end="7429">pd.read_sql()</code> para consultar información desde SQLite.
</li>
</ul>
<p data-start="7472" data-end="7537">Esto permitió trabajar ambos datasets como estructuras DataFrame.</p>
<hr data-start="7539" data-end="7542">
<h2 data-start="7544" data-end="7573" data-section-id="1ub2627">Ejecución de consultas SQL</h2>
<p data-start="7575" data-end="7709">Se desarrollaron consultas SQL para realizar análisis estadísticos sobre la base de datos. Entre las consultas realizadas se incluyen:</p>
<ul data-start="7711" data-end="7904">
<li data-start="7711" data-end="7744" data-section-id="15yr153">
Consulta completa de registros.
</li>
<li data-start="7745" data-end="7777" data-section-id="v5xict">
Promedio de notas por materia.
</li>
<li data-start="7778" data-end="7814" data-section-id="1a39h9p">
Cantidad de registros por materia.
</li>
<li data-start="7815" data-end="7872" data-section-id="10d2n4d">
Filtrado de estudiantes con alto rendimiento académico.
</li>
<li data-start="7873" data-end="7904" data-section-id="16gcyap">
Cálculo del promedio general.
</li>
</ul>
<hr data-start="7906" data-end="7909">
<h2 data-start="7911" data-end="7937" data-section-id="1g6zots">Integración de datasets</h2>
<p data-start="7939" data-end="8157">Una vez cargados ambos datasets, se realizó una unión mediante el campo <code data-start="8011" data-end="8026">id_estudiante</code> usando la función <code data-start="8045" data-end="8054">merge()</code> de Pandas. Esto permitió combinar información demográfica y académica en un único dataset consolidado.</p>
<hr data-start="8159" data-end="8162">
<h2 data-start="8164" data-end="8195" data-section-id="yjzmkb">Generación del dataset final</h2>
<p data-start="8197" data-end="8391">Después de integrar la información, se exportó un nuevo archivo denominado <code data-start="8272" data-end="8291">dataset_final.csv</code>, el cual contiene la información consolidada utilizada para las visualizaciones y análisis finales.</p>
<hr data-start="8393" data-end="8396">
<h1 data-start="8398" data-end="8448" data-section-id="1vmbh48">4.1 Descripción de las visualizaciones generadas</h1>
<p data-start="8450" data-end="8576">Con el objetivo de interpretar visualmente los datos obtenidos, se desarrollaron varias visualizaciones utilizando Matplotlib.</p>
<h2 data-start="8578" data-end="8610" data-section-id="hwzfq5">Promedio de notas por carrera</h2>
<p data-start="8612" data-end="8807">Se generó un gráfico de barras para representar el promedio académico de cada carrera universitaria. Esta visualización permitió identificar diferencias en el rendimiento promedio entre carreras.</p>
<hr data-start="8809" data-end="8812">
<h2 data-start="8814" data-end="8852" data-section-id="1jfq0u2">Cantidad de estudiantes por carrera</h2>
<p data-start="8854" data-end="9037">Se desarrolló un gráfico de barras para mostrar la distribución de estudiantes según la carrera universitaria. Esto permitió observar qué carreras presentan mayor número de registros.</p>
<hr data-start="9039" data-end="9042">
<h2 data-start="9044" data-end="9076" data-section-id="jzit3i">Promedio de notas por materia</h2>
<p data-start="9078" data-end="9178">Mediante un gráfico de barras se analizaron las materias con mayores y menores promedios académicos.</p>
<hr data-start="9180" data-end="9183">
<h2 data-start="9185" data-end="9220" data-section-id="dipksx">Relación entre asistencia y nota</h2>
<p data-start="9222" data-end="9468">Se utilizó un gráfico de dispersión para analizar la posible relación entre el porcentaje de asistencia y las calificaciones obtenidas por los estudiantes. Esta visualización permitió observar tendencias relacionadas con el rendimiento académico.</p>
<hr data-start="9470" data-end="9473">
<h1 data-start="9475" data-end="9492" data-section-id="asjgq0">5. Conclusiones</h1>
<p data-start="9494" data-end="9655">El desarrollo del proyecto permitió aplicar un flujo completo de análisis de datos utilizando herramientas ampliamente empleadas en ciencia de datos y analítica.</p>
<p data-start="9657" data-end="9875">Se logró integrar información proveniente de diferentes fuentes de datos, específicamente un archivo CSV y una base de datos SQLite, demostrando la capacidad de Pandas para consumir y unificar información estructurada.</p>
<p data-start="9877" data-end="10043">Asimismo, el uso de SQL permitió realizar consultas y cálculos estadísticos directamente sobre la base de datos, facilitando el análisis académico de los estudiantes.</p>
<p data-start="10045" data-end="10274">Las visualizaciones generadas mediante Matplotlib permitieron interpretar los resultados de forma clara y comprensible, evidenciando patrones relacionados con el rendimiento académico, la asistencia y la distribución estudiantil.</p>
<p data-start="10276" data-end="10520">Finalmente, el proyecto permitió fortalecer conocimientos relacionados con Python, análisis de datos, consultas SQL, integración de datasets y visualización de información, consolidando competencias fundamentales en el área de ciencia de datos.</p>
<hr data-start="10522" data-end="10525">
<h1 data-start="10527" data-end="10544" data-section-id="pea4ir">6. Bibliografía</h1>
<ul data-start="10546" data-end="10986" data-is-last-node="" data-is-only-node="">
<li data-start="10546" data-end="10645" data-section-id="1i7wbzk">
<span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">pandas</span></span>. (2025). <em data-start="10595" data-end="10617">Pandas Documentation</em>. <a data-start="10619" data-end="10645" rel="noopener" target="_new" class="decorated-link" href="https://pandas.pydata.org/">https://pandas.pydata.org/</a>
</li>
<li data-start="10647" data-end="10747" data-section-id="1qplu7b">
<span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">Matplotlib</span></span>. (2025). <em data-start="10696" data-end="10722">Matplotlib Documentation</em>. <a data-start="10724" data-end="10747" rel="noopener" target="_new" class="decorated-link" href="https://matplotlib.org/">https://matplotlib.org/</a>
</li>
<li data-start="10749" data-end="10845" data-section-id="1sc4xha">
<span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">Python</span></span>. (2025). <em data-start="10798" data-end="10820">Python Documentation</em>. <a data-start="10822" data-end="10845" rel="noopener" target="_new" class="decorated-link" href="https://www.python.org/">https://www.python.org/</a>
</li>
<li data-start="10847" data-end="10943" data-section-id="12vusgu">
<span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">SQLite</span></span>. (2025). <em data-start="10896" data-end="10918">SQLite Documentation</em>. <a data-start="10920" data-end="10943" rel="noopener" target="_new" class="decorated-link" href="https://www.sqlite.org/">https://www.sqlite.org/</a></li></ul><!--EndFragment-->
</body>
</html>1. Introducción

En la actualidad, el análisis de datos se ha convertido en una herramienta fundamental para la toma de decisiones en diferentes áreas, especialmente en el ámbito educativo. Las instituciones académicas generan grandes volúmenes de información relacionados con estudiantes, calificaciones, asistencia y rendimiento académico, los cuales pueden ser aprovechados mediante técnicas de análisis de datos para identificar patrones, tendencias y oportunidades de mejora.

El presente proyecto tiene como finalidad desarrollar un análisis académico de estudiantes universitarios utilizando herramientas de ciencia de datos y análisis estadístico en Python. Para ello, se emplearon dos fuentes de datos diferentes: un archivo CSV que contiene información general de estudiantes y una base de datos SQLite con registros académicos relacionados con materias, notas y asistencia.

El proyecto busca demostrar la integración de múltiples fuentes de información mediante el uso de la librería Pandas, así como la aplicación de consultas SQL y visualizaciones gráficas para interpretar los datos obtenidos. Además, se pretende evidenciar cómo las herramientas tecnológicas actuales permiten automatizar procesos de análisis y generar información útil para la comprensión del rendimiento estudiantil.

A través de este trabajo se desarrolló un flujo completo de análisis de datos que incluye generación de datasets, carga de información, integración de datos, consultas SQL, análisis exploratorio y visualización de resultados utilizando JupyterLab como entorno de desarrollo.

2. Marco teórico
Python

Python es uno de los lenguajes de programación más utilizados en el área de ciencia de datos, análisis estadístico e inteligencia artificial debido a su facilidad de uso, versatilidad y gran cantidad de librerías especializadas. Su sintaxis sencilla permite desarrollar proyectos de análisis de información de forma eficiente y escalable.

En este proyecto, Python fue utilizado como lenguaje principal para la generación de datos, conexión a bases de datos, procesamiento de información y creación de visualizaciones.

Pandas

pandas es una librería especializada en manipulación y análisis de datos estructurados. Permite trabajar con estructuras tipo DataFrame, facilitando operaciones como limpieza, transformación, agrupamiento, unión y análisis estadístico de datasets provenientes de diferentes fuentes.

Dentro del proyecto, Pandas fue utilizado para:

Cargar archivos CSV.
Consumir información desde SQLite.
Integrar datasets mediante relaciones entre tablas.
Realizar análisis estadísticos.
Exportar datasets finales.
SQLite

SQLite es un sistema de gestión de bases de datos relacional ligero y de código abierto. A diferencia de otros motores de bases de datos, SQLite funciona mediante un único archivo local, lo que facilita su implementación en proyectos académicos y de análisis de datos.

SQLite permite ejecutar consultas SQL reales para filtrar, agrupar y analizar información almacenada estructuradamente. En este proyecto se utilizó para almacenar registros académicos relacionados con materias, notas y asistencia.

SQL

SQL (Structured Query Language) es un lenguaje estándar utilizado para gestionar y consultar bases de datos relacionales. Mediante SQL es posible realizar consultas, agrupamientos, filtros y cálculos estadísticos sobre grandes volúmenes de información.

En este proyecto se emplearon consultas SQL para:

Consultar registros completos.
Calcular promedios por materia.
Obtener estadísticas académicas.
Filtrar estudiantes según su rendimiento.
Matplotlib

Matplotlib es una librería gráfica utilizada para la creación de visualizaciones en Python. Permite generar gráficos estadísticos como barras, líneas, histogramas y diagramas de dispersión.

Las visualizaciones generadas en este proyecto permitieron interpretar de forma visual los resultados académicos y comprender mejor el comportamiento de los datos.

JupyterLab

JupyterLab es un entorno interactivo utilizado ampliamente en proyectos de ciencia de datos. Permite combinar código, texto, resultados y visualizaciones dentro de un mismo documento tipo notebook.

El notebook desarrollado permitió documentar paso a paso el flujo completo del análisis realizado.

sqlite3

sqlite3 es un módulo incorporado en Python que permite conectarse y trabajar con bases de datos SQLite de manera sencilla. Este módulo facilita la creación de conexiones hacia archivos .db, así como la ejecución de consultas SQL directamente desde Python.

Mediante sqlite3 es posible:

Crear bases de datos SQLite.
Crear tablas y almacenar registros.
Ejecutar consultas SQL.
Conectar bases de datos con Pandas.
Obtener información para análisis y visualización.

En el presente proyecto, sqlite3 fue utilizado para:

Crear la base de datos universidad.db.
Establecer la conexión entre Python y SQLite.
Ejecutar consultas SQL desde JupyterLab.
Consumir información académica almacenada en la tabla notas.

La integración entre sqlite3 y Pandas permitió trabajar los datos de la base de datos como DataFrames, facilitando posteriormente el análisis estadístico y las visualizaciones.

3. Descripción del dataset usado

Para el desarrollo del proyecto se utilizaron dos datasets provenientes de diferentes fuentes de información, con el objetivo de integrar datos estructurados mediante herramientas de análisis de datos.

Dataset CSV

El primer dataset corresponde a un archivo CSV denominado estudiantes.csv, el cual contiene información general de estudiantes universitarios. Este dataset fue generado artificialmente mediante Python y contiene un total de 5000 registros.

Las columnas utilizadas fueron:

Campo	Descripción
id_estudiante	Identificador único del estudiante
nombre	Nombre completo del estudiante
carrera	Carrera universitaria
edad	Edad del estudiante
genero	Género del estudiante
semestre	Semestre académico actual

La información contenida en este dataset permite realizar segmentaciones y análisis demográficos relacionados con la población estudiantil.

Dataset SQL

El segundo dataset fue almacenado en una base de datos SQLite llamada universidad.db, específicamente en una tabla denominada notas. Este dataset contiene información académica relacionada con materias, notas y asistencia.

La tabla cuenta con 5000 registros y las siguientes columnas:

Campo	Descripción
id_nota	Identificador único del registro
id_estudiante	Identificador del estudiante
materia	Nombre de la materia
nota	Calificación obtenida
asistencia	Porcentaje de asistencia

Este dataset permitió realizar análisis académicos y establecer relaciones entre el rendimiento estudiantil y variables como asistencia y carrera.

4. Descripción de los pasos realizados en el proyecto

El desarrollo del proyecto se realizó siguiendo una metodología estructurada de análisis de datos.

Generación del dataset CSV

Inicialmente se desarrolló un script en Python para generar un archivo CSV con 5000 registros de estudiantes. Para ello se utilizaron estructuras de datos y funciones aleatorias que permitieron construir información académica simulada.

Creación de la base de datos SQLite

Posteriormente, se creó una base de datos SQLite denominada universidad.db. Mediante Python y Pandas se generaron 5000 registros académicos correspondientes a notas, materias y asistencia, los cuales fueron almacenados en la tabla notas.

Carga de datos mediante Pandas

Los dos datasets fueron cargados en JupyterLab utilizando la librería Pandas:

pd.read_csv() para consumir el archivo CSV.
pd.read_sql() para consultar información desde SQLite.

Esto permitió trabajar ambos datasets como estructuras DataFrame.

Ejecución de consultas SQL

Se desarrollaron consultas SQL para realizar análisis estadísticos sobre la base de datos. Entre las consultas realizadas se incluyen:

Consulta completa de registros.
Promedio de notas por materia.
Cantidad de registros por materia.
Filtrado de estudiantes con alto rendimiento académico.
Cálculo del promedio general.
Integración de datasets

Una vez cargados ambos datasets, se realizó una unión mediante el campo id_estudiante usando la función merge() de Pandas. Esto permitió combinar información demográfica y académica en un único dataset consolidado.

Generación del dataset final

Después de integrar la información, se exportó un nuevo archivo denominado dataset_final.csv, el cual contiene la información consolidada utilizada para las visualizaciones y análisis finales.

4.1 Descripción de las visualizaciones generadas

Con el objetivo de interpretar visualmente los datos obtenidos, se desarrollaron varias visualizaciones utilizando Matplotlib.

Promedio de notas por carrera

Se generó un gráfico de barras para representar el promedio académico de cada carrera universitaria. Esta visualización permitió identificar diferencias en el rendimiento promedio entre carreras.

Cantidad de estudiantes por carrera

Se desarrolló un gráfico de barras para mostrar la distribución de estudiantes según la carrera universitaria. Esto permitió observar qué carreras presentan mayor número de registros.

Promedio de notas por materia

Mediante un gráfico de barras se analizaron las materias con mayores y menores promedios académicos.

Relación entre asistencia y nota

Se utilizó un gráfico de dispersión para analizar la posible relación entre el porcentaje de asistencia y las calificaciones obtenidas por los estudiantes. Esta visualización permitió observar tendencias relacionadas con el rendimiento académico.

5. Conclusiones

El desarrollo del proyecto permitió aplicar un flujo completo de análisis de datos utilizando herramientas ampliamente empleadas en ciencia de datos y analítica.

Se logró integrar información proveniente de diferentes fuentes de datos, específicamente un archivo CSV y una base de datos SQLite, demostrando la capacidad de Pandas para consumir y unificar información estructurada.

Asimismo, el uso de SQL permitió realizar consultas y cálculos estadísticos directamente sobre la base de datos, facilitando el análisis académico de los estudiantes.

Las visualizaciones generadas mediante Matplotlib permitieron interpretar los resultados de forma clara y comprensible, evidenciando patrones relacionados con el rendimiento académico, la asistencia y la distribución estudiantil.

Finalmente, el proyecto permitió fortalecer conocimientos relacionados con Python, análisis de datos, consultas SQL, integración de datasets y visualización de información, consolidando competencias fundamentales en el área de ciencia de datos.

6. Bibliografía
pandas. (2025). Pandas Documentation. https://pandas.pydata.org/
Matplotlib. (2025). Matplotlib Documentation. https://matplotlib.org/
Python. (2025). Python Documentation. https://www.python.org/
SQLite. (2025). SQLite Documentation. https://www.sqlite.org/