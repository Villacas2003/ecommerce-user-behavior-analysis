🛒 Análisis del Embudo de Conversión y Test A/A/B — App de E-commerce Alimenticio

Este proyecto analiza el comportamiento de los usuarios dentro de una aplicación de una empresa emergente que vende productos alimenticios.
El objetivo principal es comprender cómo los usuarios avanzan a través del embudo de ventas y evaluar los resultados de un test A/A/B para determinar si un cambio en las fuentes tipográficas de la aplicación afecta la conversión.

📁 Contexto del Proyecto

La empresa desea mejorar su rendimiento comercial y validar si introducir una nueva fuente tipográfica podría impactar la experiencia del usuario. Para ello, se proporcionan:

Eventos de comportamiento de usuarios dentro de la app

Acciones registradas en cada etapa del embudo

Asignación de usuarios en grupos para un experimento A/A/B

Este análisis se desarrolla con el mismo dataset utilizado para la exploración general, reflejando una situación real en la que los análisis de uso y los experimentos conviven simultáneamente.

🎯 Objetivos del Análisis
🔹 1. Construcción del Embudo de Conversión

Identificar cómo los usuarios avanzan desde la primera interacción hasta la compra.

Determinar cuántos usuarios completan cada etapa.

Detectar en qué etapas hay mayor fricción o abandono.

🔹 2. Evaluación del Test A/A/B

El equipo de diseño desea cambiar las fuentes de toda la aplicación, pero la gerencia teme que el cambio pueda resultar intimidante para los usuarios.

Para tomar una decisión basada en datos, se realiza un experimento:

Grupo A (control 1): fuente antigua

Grupo A (control 2): fuente antigua

Grupo B (tratamiento): fuente nueva

El uso de dos grupos A permite evaluar:

La estabilidad del experimento

Si existen diferencias inesperadas entre grupos equivalentes

La cantidad de datos necesarios para futuros experimentos

La presencia de posibles sesgos

🧪 Metodología

Limpieza y preparación del dataset

Análisis exploratorio del comportamiento de usuarios

Construcción del funnel paso a paso

Visualización de tasas de conversión por etapa

Evaluación de diferencias entre grupos A/A y A/B

Pruebas estadísticas con:</br>
‣ Prueba de proporciones
‣ Nivel de significancia estándar α = 0.05
‣ Ajuste del riesgo de falsos positivos por múltiples pruebas

📌 Conclusiones del Proyecto
1. Ajustar la significancia a 0.1 NO es recomendable

Con 10 pruebas de hipótesis:

Con α = 0.05, la probabilidad de tener al menos un falso positivo ≈ 40%

Con α = 0.1, la probabilidad aumenta a ≈ 65%

Por lo tanto, no conviene reducir el rigor estadístico.

2. Ninguna prueba mostró diferencias estadísticamente significativas

Ninguna de las comparaciones entre:

A vs A

A vs B

arrojó un p-valor < 0.005, criterio sugerido para evitar falsos positivos múltiples.

3. Conclusión final: continuar con la fuente antigua

El experimento no muestra evidencia para justificar el cambio.
Los grupos tienen comportamientos estadísticamente similares, por lo que no hay impacto positivo del nuevo diseño.

🛠️ Tecnologías Utilizadas

Python

Pandas

NumPy

Matplotlib / Seaborn / Plotly

SciPy (pruebas de hipótesis)

Estadística inferencial

Análisis de embudos

📂 Contenido del Repositorio

ecommerce_user_behavior.ipynb   # Notebook con el análisis completo

README.md                       # Documentación del proyecto

✨ Autor

Carlos Villa
Analista de Datos | Python | SQL | A/B Testing
GitHub: https://github.com/Villacas2003
