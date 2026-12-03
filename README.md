# Análisis de clientes y segmentación · ConnectaTel (telecomunicaciones)

**Herramientas:** Python (pandas, NumPy) · Matplotlib · Seaborn · Estadística descriptiva · Método IQR
**Mi rol:** proyecto individual: limpieza y validación de datos, perfil estadístico, segmentación de clientes y recomendaciones. Desarrollado en el bootcamp de Data Analytics de TripleTen.

## 🎯 Contexto y problema
ConnectaTel es una empresa de telecomunicaciones en Latinoamérica con dos planes (**Básico** y **Premium**). Quería entender cómo usan sus servicios los clientes para **ajustar su oferta de planes y detectar oportunidades comerciales**.

**Datos (hasta 2024):** 3 tablas: planes, ~4.000 clientes y ~40.000 registros de uso (llamadas y mensajes).

## 🛠️ Solución
1. **Calidad de datos:** revisé nulos, valores inválidos ("sentinels") y fechas imposibles.
2. **Perfil por cliente:** agregué el uso por usuario (llamadas, mensajes, minutos) y lo uní con los datos demográficos.
3. **Distribuciones y outliers:** histogramas por plan y boxplots, con límites calculados con el método **IQR**.
4. **Segmentación:** por nivel de uso (Bajo, Medio, Alto) y por edad (Joven, Adulto, Adulto Mayor).
5. **Insight ejecutivo** con recomendaciones para el negocio.

## 🧠 Mis decisiones (y por qué)
- **No todo nulo es un error.**
  - `churn_date` está vacío en el 88 % de los casos porque esos clientes **siguen activos**.
  - `duration` y `length` están vacíos según el tipo de registro: una llamada no tiene longitud de mensaje.
  - Los dejé tal cual en lugar de imputarlos.
- **Corregí solo lo que era claramente inválido:**
  - edad `-999`, reemplazada por la mediana;
  - ciudad `"?"`, marcada como faltante;
  - 40 fechas de registro en **2026**, imposibles para datos hasta 2024, marcadas como nulas.
- **`city` (~14 % faltante) no se imputó.** No hay forma objetiva de adivinar la ciudad de un cliente, así que esas filas se excluyen solo de los análisis por ubicación.
- **Mantuve los outliers de uso.** Valores como 155 minutos o 17 mensajes son plausibles, no errores, y representan justamente a los **clientes de alto consumo**, que son los más interesantes para el negocio.

## 📈 Resultados
- La base es mayormente de **uso medio** (~2.945 clientes). El segmento de **alto uso** es pequeño (~290), pero consume mucho más que el resto.
- El plan **Básico domina todos los segmentos** (64,9 % vs 35,1 %), incluidos los clientes de alto uso.
- Los clientes de alto uso en Básico pagan **cargos extra más caros** (0,10 USD/min y 0,08 USD/mensaje, frente a 0,07 y 0,05 en Premium).

## 💡 Recomendaciones
- **Crear un plan intermedio ("Plus") o un add-on** para los clientes de alto uso que hoy están en Básico.
- **Campañas de upgrade a Premium** para adultos y adultos mayores de uso medio-alto, mostrando el ahorro frente a los cargos extra.
- **Revisar el precio por minuto y por mensaje extra** del plan Básico.

## 📁 Archivos
| Archivo | Descripción |
|---|---|
| `connectatel_analisis_clientes.ipynb` | Notebook con todo el análisis, gráficos e insight ejecutivo |

> Los datasets pertenecen al programa de TripleTen y no se incluyen en el repositorio. Para ejecutar el notebook, coloca `plans.csv`, `users_latam.csv` y `usage.csv` en una carpeta `datasets/` e instala `pandas numpy matplotlib seaborn`.

---
📂 Este proyecto forma parte de mi **[portafolio de análisis de datos](https://github.com/Dieguito0o/portafolio-data-analyst)**.
