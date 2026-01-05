# 📊 TelecomX – Análisis de Evasión de Clientes (Churn)

## 🧠 Descripción del Proyecto
Este proyecto tiene como objetivo analizar la **evasión de clientes (Churn)** en la empresa ficticia **TelecomX**, utilizando técnicas de **análisis exploratorio de datos (EDA)** con Python.  
El análisis busca identificar patrones y factores que influyen en la cancelación del servicio, con el fin de apoyar la toma de decisiones estratégicas orientadas a la **retención de clientes**.

---

## 🎯 Objetivo del Análisis
- Comprender el comportamiento de los clientes que abandonan el servicio.
- Identificar variables clave asociadas a la evasión.
- Generar insights accionables para reducir el churn.

---

## 📁 Dataset
- **Fuente:** Archivo JSON (`TelecomX_Data.json`)
- **Registros:** 7.043 clientes
- **Variables:** 21 columnas
- **Tipo de datos:** Variables categóricas y numéricas

Principales grupos de variables:
- Información del cliente
- Servicios contratados
- Información de facturación
- Variable objetivo: `Churn`

---

## 🛠️ Tecnologías Utilizadas
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Google Colab / Jupyter Notebook**
- **Git & GitHub**

---

## 🧹 Limpieza y Tratamiento de Datos
Durante esta etapa se realizaron los siguientes procesos:

- Carga de datos desde archivo JSON.
- Conversión a DataFrame de Pandas.
- Revisión de valores nulos y duplicados.
- Corrección de inconsistencias en variables categóricas.
- Conversión de tipos de datos (ej. cargos totales a numéricos).
- Validación final de estructura y tipos del dataset.

El resultado fue un dataset limpio, coherente y listo para análisis exploratorio.

---

## 📊 Análisis Exploratorio de Datos (EDA)

### 🔹 Análisis Descriptivo
Se calcularon métricas estadísticas (media, mediana, desviación estándar, etc.) para comprender la distribución de variables numéricas como:
- Tiempo de permanencia (`tenure`)
- Cargos mensuales
- Cargos totales

### 🔹 Distribución de Evasión
Se analizó la proporción de clientes que:
- Permanecieron en el servicio
- Cancelaron el servicio (Churn)

### 🔹 Evasión por Variables Categóricas
Se evaluó el churn en función de:
- Tipo de contrato
- Método de pago
- Género

### 🔹 Evasión por Variables Numéricas
Se utilizaron boxplots para analizar la relación entre churn y:
- Tiempo de permanencia
- Cargos mensuales

---

## 📌 Principales Hallazgos (Insights)

- Los clientes con **contrato mensual** presentan una **mayor tasa de evasión**.
- El método de pago **Electronic Check** está fuertemente asociado al churn.
- Clientes con **menor tiempo de permanencia** tienden a cancelar con mayor frecuencia.
- Los clientes que cancelan suelen tener **cargos mensuales más altos**.
- El género no presenta una diferencia significativa en la evasión.

---

## 💡 Recomendaciones Estratégicas

- Incentivar contratos de mayor duración mediante beneficios o descuentos.
- Revisar la experiencia de pago para clientes con *Electronic Check*.
- Implementar estrategias de retención temprana para clientes nuevos.
- Analizar planes con cargos mensuales altos y ofrecer alternativas más flexibles.
- Diseñar campañas personalizadas basadas en el perfil del cliente.

---

## 📌 Conclusión
El análisis exploratorio permitió identificar factores clave que influyen en la evasión de clientes. Estos insights pueden ser utilizados como base para estrategias de retención, optimización de servicios y futuros modelos predictivos de churn.

---

## 🚀 Próximos Pasos
- Ingeniería de características
- Modelado predictivo (Machine Learning)
- Evaluación de modelos de churn
- Dashboard interactivo

---

## 👤 Autor
**Harold David Pérez**  
Proyecto académico – Ciencia de Datos  
