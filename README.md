# 📊 Análisis ConnectaTel

## 🎯 Objetivo del proyecto

Como **analista de datos**, el objetivo de este proyecto es evaluar el **comportamiento de los clientes** de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta el año 2024.

A través de este análisis se busca:
- Explorar, limpiar y validar la calidad de los datos de clientes, planes y uso de servicios.
- Construir un **perfil estadístico** de los clientes (edad, ciudad, plan, comportamiento de uso).
- Detectar **patrones de comportamiento** y valores extremos (outliers) en el uso de llamadas y mensajes.
- **Segmentar** a los clientes por nivel de uso y por edad.
- Traducir los hallazgos en **conclusiones accionables** para el negocio (oportunidades comerciales, ajustes de planes, retención de clientes).

## 🗂️ Datasets utilizados

El proyecto trabaja con tres datasets ubicados en `/datasets/`:

| Dataset | Descripción | Columnas principales |
|---|---|---|
| `plans.csv` | Información de los planes actuales | `plan_name`, `messages_included`, `gb_per_month`, `minutes_included`, `usd_monthly_pay`, `usd_per_gb`, `usd_per_message`, `usd_per_minute` |
| `users_latam.csv` | Información de los clientes | `user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `plan`, `churn_date` |
| `usage.csv` | Detalle del uso real de los servicios (llamadas y mensajes) | `id`, `user_id`, `type`, `date`, `duration`, `length` |

## 🧩 Etapas del análisis

El notebook está organizado en los siguientes pasos:

1. **Carga y exploración**: importación de librerías (`pandas`, `numpy`, `seaborn`, `matplotlib`), carga de los 3 datasets y revisión preliminar de estructura, tamaño y tipos de datos.
2. **Identificación de problemas de calidad de datos**:
   - Revisión de valores nulos por columna.
   - Detección de valores inválidos y *sentinels* (ej. `age = -999`, `city = "?"`).
   - Revisión y estandarización de fechas, identificando años fuera de rango (ej. `reg_date` con año 2026).
3. **Limpieza básica de datos**:
   - Corrección de *sentinels* (edad, ciudad) y fechas imposibles.
   - Verificación de nulos como *Missing At Random* (MAR) en `duration` y `length` según el tipo de registro (`call`/`text`).
4. **Summary statistics de uso por usuario**: agregación de `usage` por `user_id` (mensajes, llamadas, minutos totales) y combinación con la tabla `users` para construir `user_profile`.
5. **Visualización de distribuciones y outliers**: histogramas de `age`, `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada` por tipo de plan, y boxplots para identificar valores extremos, con cálculo de límites mediante el método **IQR**.
6. **Segmentación de clientes**:
   - Por nivel de uso (`Bajo uso`, `Uso medio`, `Alto uso`).
   - Por edad (`Joven`, `Adulto`, `Adulto Mayor`).
   - Visualización de ambos segmentos por tipo de plan.
7. **Insight ejecutivo para stakeholders**: resumen de problemas de datos, segmentos identificados, patrones de uso extremo y recomendaciones de negocio.
8. **Publicación en GitHub**: entrega del notebook y este README de forma versionada y documentada.

## ▶️ Cómo ejecutar el notebook

### Opción A: Google Colab (recomendado)
1. Abre [Google Colab](https://colab.research.google.com/).
2. Selecciona **File → Upload notebook** y carga el archivo `.ipynb` de este repositorio (o ábrelo directamente desde GitHub con **File → Open notebook → GitHub**).
3. Sube los archivos `plans.csv`, `users_latam.csv` y `usage.csv` a la carpeta `/datasets/` de tu entorno de Colab (o móntalos desde Google Drive y ajusta las rutas de lectura si es necesario).
4. Ejecuta las celdas en orden con **Runtime → Run all**.

### Opción B: Entorno local (Jupyter Notebook / JupyterLab)
1. Clona este repositorio:
   ```bash
   git clone <https://github.com/Dieguito0o/analysis-everpeak.git>
   cd <https://github.com/Dieguito0o/analysis-everpeak.git>
   ```
2. Crea un entorno virtual e instala las dependencias necesarias:
   ```bash
   pip install pandas numpy seaborn matplotlib jupyter
   ```
3. Asegúrate de que los archivos `plans.csv`, `users_latam.csv` y `usage.csv` estén disponibles en la ruta `/datasets/` (o ajusta las rutas de `pd.read_csv()` en el notebook según la ubicación local de tus archivos).
4. Inicia Jupyter y abre el notebook:
   ```bash
   jupyter notebook
   ```
5. Ejecuta todas las celdas en orden (**Kernel → Restart & Run All**).

## 🔁 Guía rápida de reproducción

1. Verifica que tienes Python 3.x y las librerías `pandas`, `numpy`, `seaborn` y `matplotlib` instaladas.
2. Coloca los tres archivos CSV (`plans.csv`, `users_latam.csv`, `usage.csv`) en la ruta esperada por el notebook (`/datasets/`).
3. Ejecuta el notebook de principio a fin, en orden, sin saltarte celdas — algunas etapas dependen de transformaciones hechas en pasos anteriores (por ejemplo, `user_profile` se construye a partir de la limpieza previa de `users` y `usage`).
4. Revisa las celdas de texto (✍️ y 💡) donde se documentan los hallazgos e insights de cada etapa.
5. El resultado final es el DataFrame `user_profile`, que contiene el perfil combinado de cada cliente (datos demográficos + comportamiento de uso + segmentos), junto con las visualizaciones y el análisis ejecutivo del Paso 7.

## 📁 Estructura sugerida del repositorio

```
├── README.md
├── S7_Version-Estudiante-Project-ConnectaTel.ipynb
└── datasets/
    ├── plans.csv
    ├── users_latam.csv
    └── usage.csv
```
