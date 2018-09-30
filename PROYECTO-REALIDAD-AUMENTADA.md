## APLICATIVO DE REALIDAD AUMENTADA PARA LA ENSEÑANZA DE ESTRUCTURA DE DATOS Y PRESENTACIÓN DE RESULTADOS EN SHINY DASHBOARD

![Machine Learning](https://www.1and1.es/digitalguide/fileadmin/DigitalGuide/Teaser/machine-learning-t.jpg)

## 1. DEFINICIÓN PROBLEMA INVESTIGACIÓN

### 1.1. Descripción de la Realidad Problemática
En el mundo siempre han existidos tecnologías que surgen de forma experimental, en entornos de exclusivos para especialistas investigadores, pero con el pasar del tiempo se vuelven más accesibles, tanto para productores de contenidos, desarrolladores y docentes **(Ramírez, 2017)**. 

Es ahí donde se debe aprovechar las tecnologías para áreas delicadas como la educación superior, que es clave para el desarrollo de los países pues permite la generación y acumulación de capital humano, lo que a su vez permite elevar la productividad de la economía **(UNESCO, 2008)**. En el ámbito educativo, cada vez es más frecuente la incorporación de tecnologías que aportan un enriquecimiento al proceso enseñanza-aprendizaje permitiendo una adquisición integral de los conocimientos **(Alegria,2017)**.

Entre estas tecnologías tenemos, la realidad aumentada (RA), que brinda la habilidad de transferir información útil al espectro visual, en tiempo real y en cualquier lugar.

**REFERENCIAS BIBLIOGRÁFICAS:**
* Carracedo J.,Martínez C.. (2012, Mayo). Realidad Aumentada: Una Alternativa Metodológica en la Educación Primaria Nicaragüense. IEEE-RITA, 7, 102-108.
* Plan estratégico, Universidad Del Atlántico. 2009-2019. Informe sobre calidad,
pertinencia y retos de la Universidad del Atlántico. Recuperado Agosto del 2015.
http://www.uniatlantico.edu.co/uatlantico/pdf/arc_5016.pdf
* Kipper, G. y Rampolla, J. (2012). Augmented reality: an emerging technologies
guide to AR. Massachusetts: Syngress.

**BIBLIOGRAFÍA:**

* http://oa.upm.es/45985/1/Realidad_Aumentada__Educacion.pdf 
* https://documentos.redclara.net/bitstream/10786/1286/1/126%20ARprende%20Una%20plataforma%20para%20realidad%20aumentada%20en%20Educaci%C3%B3n%20Superior.pdf
* https://es.linkedin.com/pulse/la-realidad-aumentada-en-educaci%C3%B3n-superior-sergio-bravo-cucci
* http://bdigital.unal.edu.co/7416/1/raulatria.20121.pdf
* http://bdigital.unal.edu.co/1267/2/01PREL01.pdf
* http://www.scielo.br/pdf/aval/v16n3/v16n1a08
* https://www.sunedu.gob.pe/informe-bienal-sobre-realidad-universitaria/
 
**ANEXO:**
  
|Documento | Descargar|
|----------|----------|
|Una plataforma para realidad aumentada en Educación Superior|https://goo.gl/B9Q1PK|
|Informe Bienal sobre realidad aumentada|https://goo.gl/zaTnCC|
|Realidad Aumentada Educación|https://goo.gl/MD9fWC|
---
                    
### 1.2. Propuesta de Solución al Problema
Con un enfoque más productivo en torno al proceso de **aprendizaje-enseñanza** y mejor captación de los conocimientos, se ha planteado la implementación de un aplicativo basado en **Realidad Aumentada** para potenciar el aprendizaje en la materia de Estructura de datos.

El propósito del aplicativo de **Realidad Aumentada** es complementar el aprendizaje en la materia antes mencionada, con la visualización de los diferentes tópicos que se impartan en clase, siendo estos visualizados en tiempo real y en 3 dimensiones para mayor interactividad.
El objetivo final es lograr que los alumnos asimilen los conocimientos interactuando y participando de forma directa.

---
### 1.3. Presentación de Paper 

RESUMIDO POR|   TITULO  | ENLACE
------------|----------|--------
|Jorge Baltodano | Aplicación Móvil de Realidad Aumentada para la Enseñanza de la Clasificación de Seres Vivos |https://goo.gl/M4EHm9
|Jorge Baltodano|Realidad Aumentada  como Apoyo a la Formación de Ingenieros Industriales|https://goo.gl/FCpy8a
|Joshua Silva|Realidad Aumentada en la Educación: Una Tecnología Emergente|https://goo.gl/Y4siFZ
|Joshua Silva|Realidad Aumentada como Recurso Didáctico en la Enseñanza Universitaria |https://goo.gl/3Vxbcp
---
## 2. ENTENDIMIENTO DEL NEGOCIO

#### 2.1. Elaboración Project Charter
Elaborar el Project Charter es el objetivo para dar a conocer todas las especificaciones del proyecto a desarrollar como:
 * Nombre Proyecto
 * Descripción
 *Objetivos
 * Alcance
 * Limitaciones
 * Roles
 * Recursos
 * Etc.

|DESCRIPCION | ENLACE|
-------------|--------
|Project Charter|https://goo.gl/6mzeAp

#### 2.2. Elaboración del Cronograma Actividades
Con el objetivo de proporcionar nuestro avance de formal general por fechas y entregables cada semana detallamos el cronograma de actividades.

|DESCRIPCION | ANLACE |
-------------|---------
|Diagrama Actividades|https://goo.gl/3mucYv|


#### 2.3. Elaboración de Papers
#### 2.4. Presentación Demo N1

## 3.PLATAFORMA DE IMPLEMENTACION 

> Configuración de plataforma AZURE 

Para la realización del Proyecto y fines mismo, se ha hecho uso de la plataforma AZURE para la instalación del resto de herramientas.

![Plataforma AZURE](https://i.imgur.com/yWwXyyt.jpg)

> Configuración de Maquina Virtual Linux 

Para la realización e instalacion de los programas como Rstudio server, Jupyter lab, phpmyadmin, mariadb se ha utilizado como sistema operativo Ubuntu 16.04.5 LTS.
![Ubuntu Azure](https://i.imgur.com/9GOHf98.jpg) 

> Configuración de Apache (Servidor web)

Para la instalación de Phpmyadmin y mariadb se ha utilizado  el servidor web **APACHE
![Apache](https://i.imgur.com/fnVLFrb.jpg)

> Configuración de Rstudio Server

Para la utilización del lenguaje R se hará uso de **RServerStudio,además servirá para la utilización de varios paquetes indispensables para el proyecto, entre ellos tenemos: shiny, shinyDashborad, Dplyr, ect.
![R server Studio](https://i.imgur.com/pPTXsjB.jpg)

> Configuración de MariaDB (Servidor)

Para la carga de los datos masivos y el almacenamiento preliminar para el preprocesamiento de datos.
![MariaDb](https://i.imgur.com/luZjIxs.jpg)

> Configuración de Jupyter Lab

Jupyter Lab es un cuaderno que permite la integración de varios kernel para lenguajes de programación, especialmente servirá para python y R según las necesidades del proyecto.
![Jupyter Lab](https://i.imgur.com/013FI9Z.jpg)

> Configuración de Unity 3D

Unity es el motor de Base de datos para poder lograr el proyecto de realidad aumentada y posiblemente realidad mixta
![Unity](https://i.imgur.com/2e3IJ8H.jpg)

> Configuración de Vuforia

Vuforia es un framework para unity para poder hacer realidad aumentada y poder lograr ver los objetos en otra realidad
![Vuforia](https://i.imgur.com/OaK6nEE.jpg)

> Configuración de Blender 3D

La herramienta Blender 3D permitirá el modelamiento de objetos 3D para poder tener un mejor desempeño y visualización con realidad aumentada.
![Blender 3D](https://i.imgur.com/YIxaban.jpg)

> Lenguajes Programacion C++, R. php, Python ,bash 

Uso del Lenguaje R
![Lenguaje R](https://i.imgur.com/QCFpZEh.jpg)

Uso del Lenguaje Python
![Lenguaje R](https://i.imgur.com/vTWN7K3.jpg)

### RECOLECCIÓN DE DATOS Y DATASETS
* Manejo de  Dataset Publicos
* Lectura Json
* Lectura XML
* Lectura CSV
* Lectura XLSX
* Lectura ARF
* Lectura HTML
* Lectura de Logs

### DISEÑO BASE DATOS
*Diseño de Base Datos Estructuras
* Implementación de Modelo Físico
* Poblado Masivo
* Serialización Datos

### PREPARACIÓN DE LOS DATOS
* Limpieza
* Imputación
* Normalizacion
* Eliminación de Outliers
* Eliminación de valores anómalos
* Codificación de Sistema de caracteres
* Muestreo
* Escalamiento
* Resolución de Caso de Estudio

### EXPLORACIÓN DATOS
* Estadística Descriptiva
* Gratificas de Entrada
* Gráficos de dos  Entradas
* Gráficos 3D
* Regresión Lineal
* Métricas de Similaridad
* Distancia Euclidiana
* Distancia de Manhatan
* Distancia Coseno
* Clasificación (KNN)

### VISUALIZACIÓN DATOS
* Primitivas Gráficas
* Interfaz Usuario
* Experiencia Usuario
* Dashboards

### DESARROLLO DE DEMOS
* Demos beta
* Demos v.1
* Demos v.2