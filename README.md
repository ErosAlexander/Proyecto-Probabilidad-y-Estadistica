# 📊 Proyecto Final de Estadística - Parte 2

## 📋 Descripción
Este proyecto forma parte del **Curso de Estadística - Parte 2** y se enfoca en el análisis de **probabilidades, muestreo y estimación** utilizando datos de la **Encuesta Nacional por Muestreo de Hogares (PNAD) de Brasil 2015**.

---

## 🎯 Objetivos
- Analizar **distribuciones de probabilidad** (binomial y normal)  
- Realizar **estimaciones de parámetros poblacionales**  
- Calcular **tamaños de muestra** para diferentes niveles de confianza  
- Determinar **costos de investigación** basados en restricciones presupuestarias  

---

## 📊 Dataset
**Fuente:** Instituto Brasileño de Geografía y Estadística (IBGE) - PNAD 2015  

**Variables utilizadas:**

| Variable | Descripción |
|----------|------------|
| `Ingreso` | Ingresos mensuales del trabajo principal (R$) |
| `Edad` | Edad del residente en años |
| `Altura` | Altura del habitante en metros |
| `UF` | Unidad Federal (estado) |
| `Sexo` | Género (0: Masculino, 1: Femenino) |
| `Años de Estudio` | Nivel educativo (1-17) |
| `Color` | Grupo étnico (0, 2, 4, 6, 8, 9) |

---

## 🛠️ Tecnologías Utilizadas
- **Python 3.6.5** 🐍  
- **Google Colab** ☁️  
- **Librerías:**  
  - `pandas` 📊 para manipulación de datos  
  - `numpy` 🔢 para cálculos numéricos  
  - `scipy` 📈 para funciones estadísticas  
  - `matplotlib` / `seaborn` 🎨 para visualización de datos  

---

## 📁 Estructura del Proyecto
### Problema A: Distribución Binomial
- **Objetivo:** Calcular la probabilidad de seleccionar grupos con proporción específica de hombres/mujeres  
- **Resultado:** Probabilidad de 26.68% para grupos de 7 hombres y 3 mujeres  

### Problema B: Promedio de Distribución Binomial
- **Objetivo:** Determinar cuántos grupos son necesarios para obtener 100 grupos con la proporción deseada  
- **Resultado:** Se necesitan aproximadamente 375 grupos  

### Problema C: Estimación y Muestreo
- **Muestreo aleatorio simple:** n=200, random_state=101  
- **Media muestral:** R$ 1964.21  
- **Desviación estándar:** R$ 3139.89  

**Tamaños de muestra para diferentes niveles de confianza:**
- 90% → 691 elementos  
- 95% → 982 elementos  
- 99% → 1695 elementos  

**Costos de investigación:**
- 90% → R$ 69,100.00  
- 95% → R$ 98,200.00  
- 99% → R$ 169,500.00  

**Intervalo de confianza (95%):** R$ 1767.82 - R$ 2160.59  
**Margen de error optimizado:** 8.09% con presupuesto disponible  
**Costo para margen de error del 5%:** R$ 392,700.00  

---

## 🚀 Cómo Ejecutar
1. Abrir el notebook en **Google Colab**  
2. Asegurarse de tener el archivo `datos.csv` en el entorno  
3. Ejecutar las celdas en orden secuencial  
4. Los resultados se mostrarán en pantalla  

---

## 📊 Resultados Clave
- La proporción de hombres como jefes de hogar es aproximadamente **70%**  
- Para un **margen de error del 10%**, el nivel de confianza viable dentro del presupuesto es **95%**  
- El estudio con las especificaciones del cliente costaría **R$ 98,200.00**  

---

## 👨‍💻 Autor
Proyecto desarrollado como parte del **Curso de Estadística - Parte 2**  

---

## 📄 Licencia
Este proyecto utiliza **datos públicos del IBGE** para fines **educativos y de investigación**.
