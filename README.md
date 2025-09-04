# Megaline Tariff Analysis

Proyecto de análisis estadístico realizado para el operador de telecomunicaciones **Megaline**, con el objetivo de determinar qué plan de prepago (**Surf** o **Ultimate**) genera más ingresos y entender el comportamiento de los clientes.

---

##  Objetivo del proyecto
- Analizar el uso de llamadas, SMS y datos por parte de los clientes.  
- Calcular los ingresos generados por cada usuario de acuerdo a su tarifa.  
- Comparar los ingresos medios entre los planes **Surf** y **Ultimate**.  
- Evaluar si existen diferencias significativas en los ingresos según la región (NY/NJ vs otras regiones).  
- Aplicar pruebas estadísticas para validar hipótesis de ingresos.  

---

##  Metodología
1. **Exploración y preparación de datos**
   - Limpieza de datos, tratamiento de valores ausentes y conversión de tipos.  
   - Cálculo de minutos, SMS, datos y facturación mensual por usuario.  
   - Creación de tablas agregadas mensuales.  

2. **Análisis descriptivo**
   - Distribuciones de llamadas, SMS y datos.  
   - Estadísticos básicos: media, varianza y desviación estándar.  
   - Visualización con histogramas y comparaciones por plan.  

3. **Pruebas de hipótesis**
   - H₀: El ingreso promedio de los usuarios del plan **Ultimate** = ingreso promedio del plan **Surf**.  
   - H₀: El ingreso promedio de los usuarios de NY/NJ = ingreso promedio de usuarios de otras regiones.  
   - Contrastes con test t de Student, con nivel de significancia α=0.05.  

---

##  Resultados
- Los usuarios del plan **Ultimate** generan **más ingresos promedio** que los del plan **Surf**.  
- El uso de datos es la principal fuente de ingresos adicionales por fuera del paquete.  
- No se encontraron diferencias estadísticamente significativas entre los ingresos de clientes de **NY/NJ** y el resto de regiones.  

---

## Tecnologías utilizadas
- **Python**: pandas, numpy, scipy, matplotlib, seaborn  
- **Jupyter Notebook**  
- **Pruebas estadísticas**: test t de Student  
