# Modelo de Reposición Predictiva para Riesgo de Inventario

**Autor:** Juan Carlos Ramírez Tinoco

## Descripción del Proyecto
Este repositorio contiene el desarrollo de una prueba técnica analítica orientada a resolver un problema crítico de negocio: la mitigación del riesgo de inventario (quiebres de stock y sobrestock). 

A través de un pipeline de Machine Learning basado en árboles de decisión (Random Forest), el proyecto modela y pronostica las señales de reposición de inventario para distintas categorías y tiendas, permitiendo anticipar la demanda y estabilizar las operaciones tras períodos de alta estacionalidad.

---

## Estructura del Repositorio

El proyecto está organizado de la siguiente manera:

*   **`notebooks/`**: Contiene `InitialPipeline.ipynb`, el cuaderno principal que documenta todo el ciclo de vida de los datos, incluyendo el Análisis Exploratorio de Datos (EDA), limpieza, ingeniería de características (lags temporales y variables de calendario) y el entrenamiento y validación de los modelos.
*   **`models/`**: Directorio destinado a almacenar los modelos serializados (ej. `modelo_reposicion_rf.pkl`) generados a través de `joblib` para su posterior despliegue.
*   **`PROCESS.md`**: Documento detallado que explica el proceso de trabajo, el flujo lógico de la solución y las herramientas utilizadas durante el desarrollo.
*   **`pixi.toml` / `pixi.lock`**: Archivos de configuración del gestor de dependencias que garantizan la reproducibilidad exacta del entorno virtual.

---

## Requisitos Previos

Para garantizar que el código sea reproducible y evitar problemas de compatibilidad de dependencias, este proyecto utiliza **[pixi](https://pixi.sh/)** como gestor de paquetes y entornos. 

Asegúrate de tener `pixi` instalado en tu sistema antes de continuar. Puedes instalarlo ejecutando:

> `curl -fsSL https://pixi.sh/install.sh | bash` (para macOS/Linux)
> `iwr -useb https://pixi.sh/install.ps1 | iex` (para Windows)

---

## Configuración y Ejecución

Sigue estos pasos para replicar el entorno y ejecutar el código:

1.  **Clonar el repositorio:**
    ```bash
    git clone [https://github.com/TuUsuario/Prueba_Tecnica_DS.git](https://github.com/TuUsuario/Prueba_Tecnica_DS.git)
    cd Prueba_Tecnica_DS
    ```

2.  **Instalar las dependencias:**
    Ejecuta el siguiente comando en la raíz del repositorio. `pixi` leerá el archivo `pixi.lock` y creará un entorno aislado con las versiones exactas de las librerías necesarias.
    ```bash
    pixi install
    ```

3.  **Ejecutar el entorno de desarrollo:**
    Para abrir Jupyter Lab dentro del entorno configurado, ejecuta:
    ```bash
    pixi run jupyter lab
    ```

4.  **Reproducir el Análisis:**
    Navega hacia la carpeta `notebooks/`, abre el archivo `InitialPipeline.ipynb` y ejecuta las celdas de forma secuencial.

---

## Impacto y Conclusiones del Modelo

Tras el entrenamiento y la validación cruzada, el modelo final (Random Forest) logró generalizar exitosamente la señal de demanda sobre datos no vistos:

*   **Rendimiento Métrico:** El modelo alcanzó un R2 de 0.702 y un WAPE global del 23.6% en validación fuera de muestra.
*   **Estabilidad Operativa:** Se identificó que, una vez superado el efecto residual de la estacionalidad post-vacacional de principios de enero, las predicciones convergen, reduciendo el error a niveles cercanos al 10% para la operación estándar (febrero).
*   **Valor Comercial:** La precisión del modelo garantiza un balance de inventario, minimizando los quiebres de stock para proteger los ingresos y aislando el riesgo de inmovilización de capital a ventanas de transición específicas.