# Proceso del Proyecto y Análisis Exploratorio de Datos (EDA)

## 1. Resumen y Caso de Negocio
Este documento describe el pipeline de procesamiento y análisis exploratorio para nuestro conjunto de datos de retail. El objetivo principal fue limpiar, validar e integrar tres fuentes de datos principales (`stores`, `calendar` y `transactions`) en una Tabla Base Analítica (ABT) unificada.

El caso de negocio para este enfoque se basa en garantizar la integridad de los datos a pesar de los puntos ciegos operativos, como los problemas de conectividad en los puntos de venta (POS). Al aislar sistemáticamente las fallas del sistema del comportamiento transaccional real, evitamos promedios sesgados y aseguramos que las tendencias de series temporales y las métricas de agregación posteriores sigan siendo estadísticamente sólidas y comercialmente viables para la toma de decisiones estratégicas.

---

## 2. Metodología y Uso de Herramientas
Es fundamental señalar que la mayor parte del tiempo de este proyecto se invirtió en el Análisis Exploratorio de Datos (EDA) para asegurar una comprensión profunda y sólida de la información. 

* **Análisis Crítico Manual:** Todo el análisis exploratorio, la evaluación de anomalías y las decisiones lógicas sobre la calidad de los datos se realizaron **sin el uso de Inteligencia Artificial**. Considero que la identificación de problemas de negocio y discrepancias (como los artefactos de coma flotante) requiere un criterio analítico humano detallado que no debe delegarse.
* **Uso Táctico de IA:** Para optimizar los tiempos de desarrollo, se utilizó IA generativa exclusivamente como herramienta de apoyo en:
    * La generación del código para los gráficos y visualizaciones del EDA.
    * El desarrollo de bloques específicos en las funciones de ingeniería de variables (proporcionando *prompts* con objetivos técnicos estrictos y predefinidos).
    * El refinamiento y estructuración de este documento Markdown, tomando como base las notas técnicas que fui documentando durante mi proceso.

---

## 3. Calidad de los Datos y Hallazgos Exploratorios

### Datos de Tiendas (`stores`)
* El conjunto de datos no contiene registros duplicados ni valores nulos, lo que indica una fuente de datos maestros limpia.
* El portafolio consta de varios formatos de tienda distribuidos en **5 regiones principales** (Centro, Norte, Occidente, Oriente, Sur).
* Las tiendas atienden predominantemente a los niveles socioeconómicos **C (27 tiendas)** y **C+ (27 tiendas)**.
* Las aperturas de tiendas ocurrieron de manera constante entre 2010 y 2022, con picos notables en **2012 (12 tiendas)** y **2019 (11 tiendas)**.

### Datos de Calendario (`calendar`)
* Todas las fechas en el conjunto de datos del calendario son estrictamente únicas.
* Los únicos datos faltantes se encontraron en la columna `holiday_name`, que contenía exactamente **407 valores nulos**.
* Estos nulos se alinean perfectamente con los días no festivos (`is_holiday` = False). Se imputaron de manera segura con la etiqueta 'regular_day'.

### Datos de Transacciones (`transactions`)
* La clave primaria compuesta (fecha + store_id + categoría) es estrictamente única.
* Se identificaron datos faltantes en métricas operativas clave: `cash_transactions` (**5.9%**), `amount_cash` (**5.9%**), `units_sold` (**3.0%**) y `avg_ticket` (**2.4%**).
* Una verificación de inconsistencias reveló que el `total_transactions` coincidía exactamente con la suma de las transacciones en efectivo y tarjeta en solo el **75%** del total de registros (y el **80%** al excluir los nulos de efectivo).
* La suma de los montos en efectivo y tarjeta coincidía estrictamente con `amount_total` en aproximadamente el **77.9%** de los registros no nulos. El análisis demostró que las diferencias restantes eran **artefactos decimales de coma flotante insignificantes**, no discrepancias financieras reales.

---

## 4. Procesamiento de Datos y Estrategia de Mitigación de Riesgos

La causa raíz de los valores de efectivo faltantes y las discrepancias resultantes se identificó como probables fallas en el sistema de Punto de Venta (POS) y caídas de conectividad que ocurren en momentos específicos del día. Para mitigar este riesgo, se implementaron las siguientes decisiones de ingeniería:

* **Imputación de Ceros para Fallas de Efectivo:** Los valores faltantes en `cash_transactions` y `amount_cash` se imputaron con **0**. Se evitó agregar una nueva columna para rastrear "fallas del sistema" ya que introduciría redundancia matemática.
* **Recálculo Dinámico de Métricas:** La variable `avg_ticket` se vio fuertemente afectada por estas caídas del sistema. Se recalculó para todos los registros nulos utilizando la fórmula: `(amount_card + amount_cash) / (cash_transactions + card_transactions)`.
* **Integración ABT:** Los datos transaccionales limpios se fusionaron con éxito con las dimensiones `stores` y `calendar` para formar una Tabla Base Analítica (ABT), optimizada para graficar agregaciones de series temporales.

---

## 5. Siguientes Pasos
Debido a las limitaciones de tiempo naturales de esta prueba técnica, el alcance actual se mantuvo enfocado en garantizar la solidez, limpieza e integración del pipeline de datos. Como siguientes pasos para evolucionar este proyecto hacia un entorno productivo, propondría:

1. **Despliegue en la Nube:** Migrar el modelo y el pipeline de procesamiento a un entorno *cloud* para permitir una ejecución programada, automatizada y escalable.
2. **Visualización y UX:** Desarrollar e integrar un tablero interactivo (*Dashboard*) que consuma la Tabla Base Analítica (ABT) final, proporcionando una interfaz visual intuitiva y una mejor experiencia de usuario para los tomadores de decisiones del negocio.