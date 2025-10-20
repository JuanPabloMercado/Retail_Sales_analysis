# **INFORME EJECUTIVO DE ANÁLISIS DE VENTAS MINORISTAS**

## **I. INTRODUCCIÓN Y CONTEXTUALIZACIÓN DEL PROYECTO**

El presente documento detalla el marco conceptual y metodológico de un proyecto de análisis de datos enfocado en el sector minorista, específicamente en el comportamiento transaccional y demográfico de los clientes de una cadena de centros comerciales o tiendas departamentales. En el entorno empresarial contemporáneo, la capacidad de transformar grandes volúmenes de datos brutos en inteligencia accionable es el factor diferenciador crucial para la toma de decisiones estratégicas, la optimización de recursos y la personalización de la experiencia del cliente.

**La era del *Big Data* en el Retail:** El sector minorista es uno de los mayores generadores de datos, con cada punto de contacto (transacciones en caja, visitas a la tienda, interacciones online) produciendo valiosa información. Este volumen de datos representa tanto un desafío como una oportunidad. El desafío radica en la complejidad de su procesamiento y la oportunidad, en la posibilidad de descubrir patrones ocultos que permitan predecir la demanda y maximizar el margen de beneficio. Este proyecto se posiciona precisamente en la intersección de estas dos fuerzas, utilizando tecnología de análisis para decodificar el comportamiento del consumidor.

Este proyecto aborda la necesidad fundamental de toda organización de *comprender a sus clientes y sus patrones de consumo*. Se utiliza un conjunto de datos que combina información de ventas, detalles de productos, datos demográficos de clientes y ubicaciones de centros comerciales para construir un panorama analítico robusto. La metodología empleada abarca desde la preparación y limpieza de datos (ETL) hasta la aplicación de consultas estructuradas mediante SQL y la posterior visualización de *insights*, todo ello orquestado en un entorno de programación moderno (Jupyter/Python). El resultado es un modelo analítico que no solo describe el pasado, sino que sienta las bases para la predicción y la optimización futura.

**Alcance del Análisis:** El foco de este estudio está en la microeconomía de la compra: la relación entre el producto (category, price, quantity), el cliente (age, gender, payment\_method) y el punto de venta (shopping\_mall). Al integrar estas variables, el análisis trasciende la mera contabilidad de ingresos, proporcionando una visión holística que puede informar decisiones de compra, distribución y marketing.

## **II. PROBLEMÁTICA Y NECESIDAD DE ABORDAJE**

### **2.1. La Problemática Central: La Paradoja de los Datos Silenciados**

La principal problemática que enfrentan las empresas minoristas es la **desconexión entre el volumen de datos generados y la extracción efectiva de conocimiento de negocio**. Si bien se registran millones de transacciones, categorías, precios y datos de clientes, a menudo esta información permanece en silos o es analizada únicamente a nivel superficial (ventas totales). Esta situación se denomina la "Paradoja de los Datos Silenciados", donde la información existe, pero su potencial estratégico no se realiza.

La falta de un análisis de datos integrado conduce a decisiones subóptimas, tales como:

1. **Gestión de Inventario Ineficiente y Costos de Oportunidad:**  
   * **Sobre-stock:** Acumulación de inventario de productos de baja demanda, lo que inmoviliza capital y genera costos de almacenamiento.  
   * **Espejo (Under-stock):** Escasez de los productos más rentables o de alta rotación, resultando en pérdidas directas por ventas no realizadas (costo de oportunidad).  
   * *Implicación:* Una visión granular del desempeño de cada categoría en cada *mall* es vital para equilibrar las existencias.  
2. **Estrategias de Marketing Genéricas y Desperdicio Presupuestario:**  
   * Campañas de mercadeo masivas que no se dirigen a segmentos específicos de clientes o que no consideran las preferencias de pago/edad.  
   * La falta de personalización resulta en un bajo **Retorno de la Inversión (ROI)** de marketing, ya que el mensaje no resuena con el público objetivo.  
   * *Implicación:* El análisis demográfico del proyecto permite la **segmentación inicial** para un marketing más dirigido.  
3. **Diseño de Tiendas y *Merchandising* Subjetivo, o Basado en Intuición:**  
   * Decisiones sobre la disposición de productos, la asignación de espacio y la presentación visual (*merchandising*) basadas en la experiencia del gestor y no en la evidencia empírica de los datos.  
   * *Implicación:* La alta correlación entre la categoría y el precio unitario (Technology vs. Clothing) debe traducirse en diferentes estrategias de exhibición y ambiente de compra.  
4. **Desconocimiento del Valor del Cliente (*CLV*) y Fuga de Capital:**  
   * Incapacidad para identificar a los clientes de alto valor. Un cliente que compra mucho y con frecuencia debe ser tratado de manera prioritaria.  
   * La ausencia de perfilación dificulta la asignación prioritaria de recursos para la fidelización, aumentando las tasas de abandono (*churn*).  
   * *Implicación:* Este análisis sienta las bases para calcular futuras métricas de CLV y Recencia, Frecuencia y Valor Monetario (RFM).

### **2.2. La Necesidad Específica: De Datos a Inteligencia Accionable**

La necesidad operativa que este proyecto busca satisfacer es doble, enfocándose en la infraestructura de datos y la producción de conocimiento:

a) Necesidad de Integración y Calidad de Datos (ETL y Data Wrangling):  
El primer paso es la unificación. Convertir dos fuentes de datos separadas (sales\_data.csv y customer\_data.csv) en un único conjunto de datos limpio y relacionalmente estructurado (utilizando un motor SQL). Esto requiere:

* **Gestión de Nulos:** La limpieza de valores nulos, particularmente en variables demográficas como la edad (age), es esencial para evitar la exclusión de registros valiosos durante el análisis o la introducción de sesgos. La imputación con la media es una técnica de compromiso que garantiza la máxima retención de datos.  
* **Ingeniería de Características:** La creación de nuevas variables (como total\_price y unit\_price) es crucial para cambiar el foco del análisis del "qué se vendió" al "**cuánto se ganó por unidad**" y al "**ingreso total por transacción**".

b) Necesidad de Inteligencia de Mercado Accionable (SQL-Driven Insights):  
El proyecto debe responder a preguntas críticas de negocio mediante el análisis profundo, lo que se logra con la capacidad de realizar consultas SQL complejas:

* **Rentabilidad vs. Volumen:** ¿Qué categorías de productos generan la mayor rentabilidad (precio unitario promedio) y cómo se compara esto con el volumen de ventas?  
* **Comportamiento Transaccional Demográfico:** ¿Existe una correlación entre el método de pago preferido, el género y la edad del cliente? Este *insight* es fundamental para optimizar los canales de cobro y el diseño de ofertas.  
* **Geografía de las Ventas:** ¿Cómo se distribuyen las ventas totales y las categorías clave entre los diferentes centros comerciales (shopping\_mall)?  
* **Disparidad de Precios:** ¿Qué categorías tienen el precio unitario más alto y cómo se relaciona esto con la cantidad vendida?

La respuesta a estas preguntas permite a la organización minorista pasar de una gestión reactiva a una **gestión proactiva e informada por datos**, impulsando el crecimiento.

## **III. CASO DE APLICACIÓN REAL: OPTIMIZACIÓN DEL RETAIL**

### **3.1. Caso de Uso: Optimización de la Ubicación de Tiendas y la Mezcla de Productos (Product Mix)**

Consideremos una cadena minorista que opera en múltiples centros comerciales (shopping\_mall). La gerencia necesita decidir en qué ubicaciones expandir el espacio de venta o realizar fuertes inversiones de marketing, y cómo adaptar la mezcla de productos ofrecida en cada lugar.

**Aplicación Directa del Proyecto:**

1. **Análisis de Desempeño por Localización y Surtido (*Assortment*):**  
   * El proyecto permite consultar las **ventas totales** y las **categorías de mayor rendimiento** por cada shopping\_mall.  
   * **Escenario:** Si un centro comercial (ej., *Mall of Istanbul*) tiene un alto volumen de transacciones en general, pero el análisis de unit\_price revela que las categorías de alto margen (ej., Technology) tienen un desempeño inferior al de otros *malls*, la conclusión no es cerrar la tienda, sino **revisar el surtido** de productos tecnológicos y la estrategia de *merchandising* en esa ubicación específica.  
   * El análisis sugiere que la inversión debería centrarse en mejorar la visibilidad de esa categoría específica.  
2. **Perfilación de Clientes por Ubicación para Personalización (*Targeting*):**  
   * Al cruzar los datos demográficos (age, gender) con la ubicación del centro comercial, se puede determinar que un *mall* específico atrae a un segmento más joven (20-30 años), mientras que otro atrae a una población de mayor edad (55+).  
   * Esto permite al equipo de marketing diseñar promociones específicas que resuenen con el perfil demográfico dominante de cada *mall*, en lugar de utilizar una campaña uniforme. Si el *mall* X atrae jóvenes, se priorizarán las promociones de Shoes y Technology con métodos de pago digitales.

Este proyecto actúa como una **prueba de concepto (PoC)** que demuestra la infraestructura necesaria para implementar este tipo de inteligencia de localización y optimización de surtido, convirtiendo la intuición en datos.

## **IV. FUNDAMENTACIÓN DEL POTENCIAL Y RELEVANCIA**

### **4.1. Fundamentación del Potencial del Proyecto (Técnico-Metodológico)**

El potencial de este proyecto reside en su **solidez metodológica, su estructura de *pipeline* y su escalabilidad**. No es simplemente un informe estático, sino un modelo analítico reproducible.

1. **Metodología ETL Completa y Rigurosa:**  
   * El proyecto va más allá del simple pd.read\_csv(). La sección de transformación de datos (manejo de fechas, imputación de nulos y creación de la columna total\_price) valida el manejo de procesos ETL.  
   * **Proceso Clave:** La unificación de las tablas mediante la clave customer\_id es una tarea de **integración de datos** fundamental, demostrando la comprensión de modelos relacionales (uno-a-muchos).  
   * Esto es esencial para conectar con sistemas de producción reales, donde los datos raramente llegan en un solo archivo plano.  
2. **Uso Estratégico de SQL para Análisis Profundo:**  
   * El empleo de SQLite in-memory para cargar el *dataset* unificado y realizar análisis demuestra la comprensión de que **SQL es el lenguaje universal del análisis de datos estructurados**.  
   * La capacidad de construir consultas que utilizan JOIN, GROUP BY y funciones de agregación como AVG, MIN, MAX valida la habilidad para transformar los datos en métricas de negocio.  
   * Esto asegura que las consultas son eficientes y reproducibles, emulando un entorno de base de datos empresarial (como PostgreSQL o MySQL).  
3. **Base para la Evolución hacia Modelos Avanzados y Predictivos:**  
   * Los *insights* obtenidos (ej. distribución de unit\_price por category, edad promedio por método de pago) son los **precursores directos** de modelos predictivos más complejos.  
   * *Escalabilidad:* Los datos limpios y estructurados que resultan de este proceso son la entrada ideal para aplicar técnicas de *Machine Learning*, como la **Segmentación RFM (Recencia, Frecuencia, Valor Monetario)** o la construcción de modelos de **regresión para predecir el ingreso total** basado en las características del cliente y la categoría.

### **4.2. Relevancia Profesional y Desarrollo de Habilidades**

Presentar este proyecto en un portafolio es altamente relevante, ya que valida el dominio de las **cinco herramientas más demandadas en el ecosistema de Data Analytics y Data Science:**

| Herramienta/Concepto | Dominio Demostrado en el Proyecto | Valor para el Empleador |
| :---- | :---- | :---- |
| **Python / Pandas** | Manipulación, limpieza y creación de nuevas variables. | Eficiencia y automatización de tareas de preprocesamiento. |
| **SQL (SQLite)** | Consultas complejas, integración de tablas (JOIN). | Capacidad para interactuar con bases de datos relacionales empresariales. |
| **Ingeniería de Características** | Creación de total\_price y unit\_price. | Habilidad para transformar datos brutos en métricas significativas. |
| **Limpieza de Datos (Imputación)** | Manejo de nulos en age. | Demuestra rigor técnico y comprensión de la calidad del dato. |
| **Visualización (Matplotlib/Seaborn)** | Generación de gráficos claros para comunicar hallazgos. | Habilidad crucial para traducir datos en lenguaje de negocio para la alta gerencia. |

Este proyecto se convierte en el equivalente a una **certificación práctica y verificable** en el ciclo de vida completo del análisis de datos.

## **V. IMPACTO Y ALCANCE**

### **5.1. Impacto Empresarial (Rentabilidad, Eficiencia y Experiencia del Cliente)**

El análisis generado tiene un impacto directo en la línea de resultados y la estrategia comercial de la empresa:

* **Aumento de la Rentabilidad mediante Enfoque:** Al identificar categorías de alto valor (Technology) y centros comerciales de alta rotación, la empresa puede optimizar sus márgenes al enfocar la inversión en los productos y lugares correctos. Esto implica **asignar el mejor personal de ventas** a las categorías de mayor margen o mayor volumen.  
* **Mejora en la Eficiencia Operacional (Supply Chain):** Una mejor comprensión de la demanda por categoría y *mall* reduce los costos de almacenamiento (inventario) y minimiza las pérdidas por obsolescencia. La precisión en la proyección de la demanda permite una cadena de suministro más ágil.  
* **Decisiones de Precios Basadas en Evidencia:** El análisis de unit\_price permite justificar estrategias de precios diferenciales entre categorías o incluso entre ubicaciones. Por ejemplo, si un producto tiene un alto precio unitario pero baja rotación en un *mall* específico, se podría justificar una promoción limitada.  
* **Fidelización del Cliente por Segmento:** El conocimiento de que un segmento (ej. jóvenes) prefiere un método de pago (Credit Card) permite alinear los beneficios del programa de fidelización (puntos extra, descuentos) con ese canal de pago, aumentando la probabilidad de repetición de compra.

### **5.2. Impacto Social (Consumo, Equidad y Transparencia)**

Aunque el proyecto es primariamente empresarial, también ofrece un impacto social indirecto significativo:

* **Comprensión de la Brecha de Consumo y Servicios Financieros:** El análisis de ventas por género y edad (gender, age) cruzado con el método de pago puede revelar patrones que reflejen el acceso a servicios financieros. Por ejemplo, una dependencia excesiva del Cash en segmentos mayores podría indicar una menor inclusión digital, permitiendo a la empresa diseñar programas de educación financiera o facilitar el uso de métodos digitales a este grupo.  
* **Optimización de la Experiencia del Consumidor:** Al mejorar la eficiencia de la cadena de suministro y el inventario, se garantiza que los productos demandados estén disponibles para los clientes, lo que mejora la satisfacción general y reduce la frustración por productos agotados.  
* **Marketing Ético y Responsable:** La segmentación demográfica obtenida permite a la empresa evitar campañas de marketing discriminatorias o engañosas, asegurando que las ofertas sean relevantes y apropiadas para el público objetivo, fomentando un consumo más consciente.

## **VI. HIPÓTESIS Y VALIDACIÓN**

### **6.1. Formulación de Hipótesis**

Para un análisis de ventas, se pueden postular las siguientes hipótesis principales, que el código en inn\_datos.ipynb ayuda a validar o refutar:

**Hipótesis 1 (Dominio de Categoría):** La categoría de productos percibida como esencial o de mayor volumen (Clothing) dominará el **volumen total de transacciones (cantidad)**, pero no necesariamente la **rentabilidad unitaria (precio)**.

* *Justificación:* La ropa y accesorios suelen ser artículos de compra frecuente y con precios unitarios moderados, impulsando el volumen total y la frecuencia de visita.

**Hipótesis 2 (Segmentación de Pago):** Existe una correlación significativa entre el método de pago (payment\_method) y la edad (age) del cliente, donde los clientes más jóvenes (20-35 años) prefieren métodos digitales (tarjeta de débito/crédito) y los clientes mayores (55+ años) presentan una mayor proporción de pago en efectivo.

* *Justificación:* Tendencias observadas en la digitalización financiera por rangos etarios, donde los grupos más jóvenes adoptan tecnologías de pago más rápidamente.

**Hipótesis 3 (Disparidad de Precio):** Las categorías que requieren mayor Inversión en Investigación y Desarrollo (I+D), exclusividad de marca o materiales especializados (Technology o Sports) presentarán un **precio unitario promedio** significativamente más alto que las categorías de consumo masivo o perecederos.

* *Justificación:* Reflejo del valor percibido, la complejidad del producto y el costo de producción/importación.

### **6.2. Estrategia de Validación (Referencia al Código)**

| Hipótesis | Consulta/Análisis en inn\_datos.ipynb | Resultado Clave para Validación |
| :---- | :---- | :---- |
| **H1** (Dominio) | Consulta que agrupa por category y calcula la suma de quantity y total\_price | La validación se da al ver la distribución de ventas por categoría. Si Clothing está a la cabeza en quantity, la hipótesis se confirma. |
| **H2** (Pago/Edad) | Consulta que agrupa por payment\_method y calcula la AVG(age). | La validación se observa al comparar el promedio de edad con el método de pago. Una media más baja para Credit Card confirmaría la tendencia digital juvenil. |
| **H3** (Precio) | **sql\_query\_price\_category** (Mínimo, Máximo y Promedio de Precio Unitario por Categoría) | La validación es directa al visualizar el precio\_unitario\_promedio y observar si Technology se posiciona consistentemente en la cima. |

## **VII. OBJETIVOS DEL PROYECTO**

### **7.1. Objetivo General**

Construir una solución analítica integral, utilizando Python, SQL y técnicas de visualización de datos, para **descubrir los patrones de compra, las tendencias demográficas y el rendimiento por categoría** dentro de las transacciones minoristas, proporcionando *insights* fundamentales para la optimización estratégica del negocio.

### **7.2. Objetivos Específicos**

1. **Garantizar la Calidad del Dato y la Integración:** Realizar un proceso de Extracción, Transformación y Carga (ETL) para fusionar los datos de ventas y clientes, manejando valores nulos (especialmente en la variable age) y garantizando la consistencia de los tipos de datos (especialmente la conversión de invoice\_date a formato *datetime*).  
2. **Modelar el Dato Relacional:** Utilizar una base de datos SQLite para cargar el conjunto de datos limpio y modelado, demostrando la capacidad de usar SQL para almacenar y consultar información estructurada.  
3. **Cuantificar la Demanda:** Analizar las categorías de productos para determinar cuáles generan el mayor **volumen** de ventas y cuáles aportan el mayor **ingreso total** (total\_price).  
4. **Evaluar la Rentabilidad Unitaria:** Calcular y comparar el **precio unitario promedio, mínimo y máximo** de cada categoría de producto para identificar las áreas de mayor valor intrínseco.  
5. **Identificar Patrones Demográficos:** Cruzar los datos de ventas con la edad, género y método de pago de los clientes para perfilar segmentos de mercado clave y validar la correlación entre edad y preferencia de pago.

## **VIII. RESULTADOS ESPERADOS Y SUGERENCIAS DE NEGOCIO**

### **8.1. Resultados Esperados (Basados en el Análisis Obtenido)**

| Resultado Esperado | Fundamento en el Código | Significado Analítico |
| :---- | :---- | :---- |
| **Validación de H3:** Technology será la categoría con el **Precio Unitario Promedio más alto**. | df\_price\_category\_sorted (Gráfico de barras) | Sugiere un alto margen o un producto de nicho, confirmando que el valor no siempre se basa en el volumen. |
| **Validación de H1:** Clothing y Cosmetics dominarán la **Frecuencia Absoluta de Transacciones**. | Gráfico de barras de ventas por categoría. | Confirma que estas categorías son los motores de volumen y tráfico de la tienda. |
| **Disparidad de Distribución:** El método de pago más común será la Credit Card, pero el Cash podría estar asociado a un segmento de edad más avanzado. | Consulta AVG(age) por método de pago. | Identifica el canal financiero dominante y segmenta por edad para ofertas de fidelización. |

### **8.2. Conclusiones y Sugerencias de Negocio**

El proyecto concluye que la cadena minorista se beneficia de una **base de clientes con poder adquisitivo diverso** que compra una mezcla de artículos de alto volumen y alto valor.

**Sugerencias de Negocio (Accionables):**

1. **Estrategia de Precio de Alto Valor:** Puesto que Technology y posiblemente Shoes tienen el precio unitario promedio más alto, la empresa debe proteger su imagen de marca en estas categorías. **Recomendación:** Crear *displays* premium y personal especializado para estas secciones.  
2. **Fidelización Basada en Género y Categoría:** Si el análisis revela que un género domina la compra de una categoría de alto volumen (ej., Clothing), se deben diseñar programas de lealtad específicos para ese segmento, asegurando la retención de clientes de alta frecuencia.  
3. **Optimización de Flujo de Pago:** Si se confirma una fuerte preferencia por Credit Card en el segmento joven, la empresa debe asegurar que todos los puntos de venta (POS) y las plataformas de *e-commerce* ofrezcan una experiencia de pago digital fluida y rápida, invirtiendo en tecnologías *contactless*.

## 