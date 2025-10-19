# Proyecto: Análisis de Rendimiento "Alura Store"

Este proyecto es un desafío de Análisis de Datos para el curso de Data Science de Alura Latam. El objetivo es simular un escenario de negocio real donde, como analistas de datos, debemos evaluar el rendimiento de cuatro sucursales para recomendar cuál de ellas debería ser vendida.

## 🎯 Objetivo Principal

El Sr. Juan, propietario de la cadena Alura Store, necesita vender una de sus cuatro tiendas para financiar un nuevo emprendimiento. Nuestra misión es analizar los datos de ventas, operativos y de satisfacción del cliente para identificar la tienda con el peor rendimiento y presentar una recomendación formal basada en evidencia.

---

## 📊 Métricas Analizadas

El análisis se centró en 5 pilares fundamentales para determinar el rendimiento de cada tienda:

1.  **💰 Facturación Total:** ¿Qué tienda genera menos ingresos?
2.  **⭐ Valoración Promedio:** ¿Qué tienda tiene los clientes más insatisfechos?
3.  **🚚 Costo Promedio de Envío:** ¿Qué tienda tiene costos operativos (envío) más altos, lo que podría desincentivar la compra?
4.  **📦 Ventas por Categoría:** ¿Existen diferencias significativas en las categorías de productos que vende cada tienda?
5.  **📈 Productos Más y Menos Vendidos:** ¿Qué productos son los motores de venta y cuáles representan inventario estancado?

---

## 🛠️ Tecnologías Utilizadas

* **Python 3.x**
* **Pandas:** Para la carga, limpieza, manipulación y agregación de los datos.
* **Matplotlib y Seaborn:** Para la generación de visualizaciones y gráficos comparativos.
* **Google Colab (Jupyter Notebook):** Como entorno de desarrollo interactivo para el análisis.

---

## 📁 Estructura del Proyecto

El repositorio contiene los siguientes archivos:

* `AluraStoreLatam.ipynb`: El notebook de Jupyter/Colab con todo el proceso de análisis, desde la carga de datos hasta la generación de gráficos y el informe final.
* `tienda_1 .csv`: Datos de ventas de la Tienda 1.
* `tienda_2.csv`: Datos de ventas de la Tienda 2.
* `tienda_3.csv`: Datos de ventas de la Tienda 3.
* `tienda_4.csv`: Datos de ventas de la Tienda 4.
* `README.md`: Este archivo, que documenta el proyecto.
* `/graficos/` (Opcional): Carpeta que contiene los gráficos generados y guardados como `.png`.
    * `analisis_facturacion.png`
    * `analisis_valoracion.png`
    * `analisis_envio.png`
    * (y otros...)

---

## 🚀 Cómo Ejecutar el Proyecto

1.  **Descargar los archivos:** Clona o descarga este repositorio.
2.  **Entorno de Colab:** Abre [Google Colab](https://colab.research.google.com/).
3.  **Subir el Notebook:** Ve a `Archivo > Subir notebook...` y selecciona `AluraStoreLatam.ipynb`.
4.  **Subir los Datos:** En el panel de la izquierda (icono de carpeta 🗂️), sube los cuatro archivos `.csv` (`tienda_1 .csv`, `tienda_2.csv`, etc.).
5.  **Ejecutar:** Sigue las celdas del notebook en orden (`Entorno de ejecución > Ejecutar todo`) para replicar el análisis completo.

---

## 📈 Conclusión y Recomendación Final

Tras analizar las cinco métricas clave, el informe concluye que la **Tienda 4** es la candidata recomendada para la venta.

### Justificación

| Tienda | Facturación Total | Valoración Promedio | Costo Envío Promedio |
| :--- | :---: | :---: | :---: |
| Tienda 1 | $1,150M | 3.98 | **$26,018** |
| Tienda 2 | $1,116M | 4.04 | $25,216 |
| Tienda 3 | $1,098M | **4.05** | $24,805 |
| Tienda 4 | **$1,038M** | 4.00 | $23,459 |

* Aunque la Tienda 1 presenta problemas operativos (la peor valoración y el envío más caro), sigue siendo la que genera más ingresos.
* La **Tienda 4** es, por un margen significativo, la que tiene la **facturación total más baja** ($1,038M). Su ventaja en costos de envío (el más bajo) no logra traducirse en un mayor volumen de ventas, lo que la identifica como el activo menos rentable de la cadena.

## 🧑‍💻 Autor

* **William **
* https://github.com/Walfarod1/Proyecto-2_Alura/upload
* *Proyecto desarrollado como parte del Desafío de Data Science de Alura Latam.*