# Proyecto 1 - Etapa 1

- Estudiante 1: Daniela Echavarria Yepes - 202111348
- Estudiante 2: Diego Alejandro Molano Roa - 202123015
- Estudiante 3: Juan Manuel Rodriguez Diaz - 202013372

***
## 1. Documentación del proceso de aprendizaje automático

En esta sección desarrollamos el **Machine Learning Canvas** como guía estructurada del proyecto.  
Este canvas permitió organizar de manera clara los elementos clave del ciclo de vida del modelo:
[CanvasML v1.2.1.docx](https://github.com/user-attachments/files/22312220/CanvasML.v1.2.1.docx)


***
## 2. Entendimiento y preparación de los datos

En esta fase se realizó un análisis exploratorio del dataset con el objetivo de conocer su tamaño, estructura, distribución de clases y principales características de los textos, lo cual permitió orientar la preparación y posterior modelado.

### 1. Exploración inicial

- Para este proyecto se utilizaron los datos [Datos_proyecto.xlsx](Datos_proyecto.xlsx) en la fase de entrenamiento y pruebas iniciales. Estos son un fragmento del dataset [OSDG Community Dataset](https://osdg.ai/news/New-release-of-OSDG-Community-dataset).

- Se identificó que el dataset contenía 2.424 registros distribuidos en tres categorías (clases).

- Se verificaron los campos disponibles y se seleccionó la variable de texto como insumo principal para el modelo, junto con la variable de etiqueta (clase).

### 2. Distribución de clases

- Se analizó la frecuencia de documentos por categoría.

- Se observó un cierto desbalance entre clases, lo que motivó luego el uso de técnicas de ponderación/balanceo durante el modelado (por ejemplo, class_weight="balanced" en los distintos modelos).

### 3. Limpieza y preprocesamiento básico

- Se normalizaron los textos (paso a minúsculas, eliminación de caracteres especiales).

- Se aplicó lemmatización/stemming para reducir palabras a su raíz.

- Se eliminaron stopwords irrelevantes.

- Con esto se redujo la dimensionalidad y el ruido en los datos textuales.

### 4. Generación de atributos

- Se construyó una representación de los textos con TF-IDF (unigramas y bigramas) para capturar tanto palabras individuales como combinaciones de dos términos.

- Se añadieron características derivadas como la longitud del texto, con el fin de explorar si la extensión podía aportar información adicional.

### 5. Análisis descriptivo

- Se revisaron ejemplos de términos más frecuentes y se evaluaron correlaciones entre palabras y clases. Esto permitió confirmar que había palabras discriminantes que justificaban el uso de modelos de clasificación.

***
***
## 3. Modelado y evaluación
Para realizar el modelado y evaluación se escogieron los siguientes modelos:

### Logistic Regression
- Modelo lineal con regularización (L2): encaja muy bien con vectores TF-IDF altamente dispersos y reduce sobreajuste penalizando pesos grandes. Funciona como una frontera lineal en un espacio de muy alta dimensión donde la linealidad suele ser sorprendentemente potente.

- Explicabilidad y control: entrega coeficientes por término y clase que ayudan a entender qué rasgos empujan la decisión. Para la organización, esto facilita: elaborar glosarios explicativos, auditar sesgos, y justificar decisiones ante terceros.

- Balanceo de clases: permite ajustar ponderaciones de clase (class_weight) para darle mayor importancia a categorías minoritarias. Esto ayuda a que el modelo no se sesgue hacia la clase mayoritaria, mejorando el recall en las menos representadas, algo crítico cuando el negocio requiere minimizar omisiones en segmentos sensibles.

### Naive Bayes
- Ajuste natural a texto: asume independencia condicional entre términos; en la práctica, con bolsas de palabras/TF-IDF, esta suposición funciona sorprendentemente bien y aprovecha la señal de frecuencia de los tokens.

- Eficiencia extrema: entrena e infiere muy rápido, crucial para: recalibrar con nuevos lotes de documentos, ejecutar A/B frecuentes, y operar con costos de cómputo bajos.

- Sesgo inductivo útil: su estructura probabilística penaliza términos irrelevantes y potencia términos muy informativos por clase (palabras “marcadoras”), lo que suele estabilizar el rendimiento cuando hay varianza léxica.

### Random Forest 
- Capta no linealidades e interacciones: a diferencia de los lineales, puede modelar combinaciones de términos (p. ej., co-ocurrencias de palabras) sin construir explícitamente n-gramas más altos, lo que abre la puerta a patrones no lineales en el lenguaje.

- Robustez a ruido: el ensamble de árboles reduce varianza y es tolerante a rasgos irrelevantes. En corpus reales (sin limpieza perfecta), esa robustez es valiosa.

- Importancias de variables: aunque en TF-IDF hay miles de features, las importancias permiten priorizar términos o depurar vocabulario, conectando con tareas de curaduría y explicabilidad de alto nivel.

- Complementariedad: aporta una familia de sesgo inductivo distinta (no lineal) respecto a Naive Bayes y Logística. Esto reduce el riesgo de que todos fallen en los mismos casos.

### Notebook del modelado
Todo el proceso completo de entrenamiento, evaluación y comparación de los tres modelos está documentado en el siguiente notebook:  
[Notebook con el proceso completo](https://github.com/BI-2025-02/Proyecto-1-Etapa-1/blob/main/P1_E1_V.Final.ipynb)


***
## 4. Resultados

### Descripción de los resultados obtenidos

**1. Naive Bayes**

- Accuracy (test): 0.963  
- F1-macro (test): 0.961  
- Validación cruzada (5-fold): 0.961 ± 0.010  

**Fortaleza:** modelo rápido y simple, con desempeño competitivo y buen balance entre clases.  
**Limitación:** aunque alcanzó un F1 ligeramente superior en test, fue menos estable en validación cruzada y ofrece menor interpretabilidad que Logistic Regression.

---

**2. Random Forest**

- Accuracy (test): 0.959  
- F1-macro (test): 0.954  
- Validación cruzada (5-fold): 0.968 ± 0.008  

**Fortaleza:** robusto frente a ruido y capaz de capturar interacciones no lineales entre términos.  
**Limitación:** requiere más recursos de cómputo y en test quedó por debajo de Logistic Regression y Naive Bayes, especialmente en recall de la clase ODS 1 (pobreza).

---

**3. Regresión Logística**

- Accuracy (test): 0.961  
- F1-macro (test): 0.957  
- Validación cruzada (5-fold): 0.969 ± 0.009  

**Fortaleza:** mostró la mejor estabilidad y generalización en validación cruzada, con AUC superiores a 0.99 y alta interpretabilidad de sus coeficientes.  
**Limitación:** en test su F1-macro fue ligeramente inferior al de Naive Bayes, y el recall en ODS 1 fue el más bajo, aunque compensado por su consistencia en múltiples corridas.

---

### Modelo seleccionado

Teniendo en cuenta los resultados, se eligió **Regresión Logística** como modelo principal porque:

- Presenta la **mayor estabilidad en validación cruzada** (F1-macro = 0.969 ± 0.009), lo que confirma su capacidad de generalización.  
- Es **interpretativo**, permitiendo analizar los coeficientes y entender qué términos son más relevantes en cada ODS.  
- Su rendimiento global es competitivo en test y consistente entre folds, reduciendo la variabilidad que se observó en Naive Bayes.  
- Aporta un buen equilibrio entre desempeño, eficiencia y explicabilidad, lo que lo hace más adecuado como modelo final para la clasificación de los ODS en los textos.  


### Palabras identificadas
#### Logistic Regression
- Clase 1: pobreza, pobre, ingreso, hogar, social, privación, protección social, protección, transferencia, nino, tasa pobreza, pobreza infantil, empleo, crecimiento, umbral 

- Clase 3: salud, atencion, medico, paciente, enfermedad, sanitario, mental, hospital, tratamiento, servicio, mortalidad, atención primario, alcohol, salud mental, medicamento 

- Clase 4: educacion, escuela, estudiante, educativo, docente, aprendizaje, escolar, alumno, profesor, ensenanza, maestro, habilidad, evaluacion, formación, superior

#### Naive Bayes
- Clase 1: pobreza, pobre, ingreso, hogar, nino, país, social, tasa, infantil, persona, tasa pobreza, pobreza infantil, crecimiento, vivir, reducir

- Clase 3: salud, atencion, servicio, paciente, medico, mental, enfermedad, sanitario, país, atencion primario, salud mental, sistema, persona, primario, tratamiento

- Clase 4: escuela, educacion, estudiante, docente, aprendizaje, educativo, escolar, alumno, sistema, evaluacion, nivel, ensenanza, programa, ocde, ano

#### Random Forest
Se presentaron problemas para procesar los features importantes por clase al no ser una función nativa del modelo. Estas son las features globales:

pobreza, salud, escuela, educacion, estudiante, pobre, atencion, ingreso, educativo, aprendizaje, escolar, paciente, hogar, enfermedad, medico, docente, alumno, ensenanza, sanitario, hospital, maestro, tasa pobreza, servicio, tratamiento, atencion primario, profesor, formacion, mental, nino, pobreza infantil

### Análisis de las palabras y estrategias recomendadas
El análisis de atributos más influyentes en cada modelo confirma que las representaciones TF-IDF capturan términos clave coherentes con la semántica de cada ODS:

- ODS 1 – Fin de la pobreza: predominan palabras ligadas a ingresos, vivienda y protección social.

- ODS 3 – Salud y Bienestar: destacan términos de atención médica, enfermedades y servicios sanitarios.

- ODS 4 – Educación de calidad: resaltan conceptos educativos como escuela, estudiante, docente y aprendizaje.

Aunque las tres técnicas coinciden en gran medida en los términos principales, Logistic Regression y Naive Bayes ofrecen interpretaciones más claras por clase. En contraste, Random Forest entrega relevancia global de atributos, lo que dificulta asignar pesos específicos a cada categoría.

#### Estrategias recomendadas

- Interpretabilidad: privilegiar modelos lineales (Naive Bayes o Logistic Regression) para análisis de políticas públicas, dado que permiten explicar con transparencia qué conceptos impulsan cada clasificación.

- Foco en ODS 1 (pobreza): implementar técnicas de balanceo de clases o enriquecimiento de datos, ya que esta categoría mostró mayor confusión con salud y educación.

- Escalabilidad: aprovechar Random Forest como respaldo robusto en escenarios con más ruido o mayor complejidad de datos, complementando la explicabilidad con Logistic Regression.

- Próximos pasos: explorar embeddings semánticos para captar relaciones más profundas entre términos y mejorar la detección de pobreza, la clase más desafiante.


### Datos de prueba

Los datos se pueden visualizar en [predicciones_validaciones.xlsx](https://github.com/BI-2025-02/Proyecto-1-Etapa-1/blob/main/predicciones_validacion.xlsx)

### Video

El video se puede visualizar en el siguiente link: https://youtu.be/r04MacDVSsk

***
## 5. Trabajo en equipo

### Roles
#### Líder de proyecto: Daniela
- Tareas:
1. Distribuir labores y modelos (1 hora)
2. Organizar timelines (1 hora)
3. Confirmación de cumplimiento de objetivos (3 hora)
#### Líder de negocio: Diego
- Tareas:
1. Análisis de las implicaciones de negocio del modelado (2 horas)
2.Creación de la presentación (4 horas)
#### Líder de datos: Juan Manuel
- Tareas:
1. Liderato del entendimiento y preparación de datos (4 horas)
2. Generación de archivos excel y csv de resultados (2 horas)
#### Líder de analítica: Daniela
- Tareas:
1. Validación de resultados (3 horas)
2. Selección del modelo principal (2 horas)

### División de puntos

- Daniela: 33.3
- Diego: 33.3
- Juan Manuel: 33.3

Los tres integrantes demostraron entendimiento del problema y proactividad en el desarrollo de las soluciones.

### Uso de IA
Durante el desarrollo del proyecto, la inteligencia artificial fue un recurso clave para aprender, explorar y resolver problemas técnicos de manera más ágil. En particular, la utilizamos en tres dimensiones:

- Aprendizaje de frameworks y modelos: recurrimos a la IA como asistente para comprender el funcionamiento de librerías como scikit-learn y spaCy, así como para clarificar conceptos de modelos de clasificación (Naive Bayes, Regresión Logística y Random Forest). Esto nos permitió acelerar la curva de aprendizaje y aplicar buenas prácticas en la implementación.

- Apoyo en la depuración de código (debugging): cuando aparecieron errores de sintaxis, conflictos con librerías o dificultades en la vectorización de textos, la IA nos ayudó a identificar las causas y proponer soluciones concretas. Este acompañamiento fue clave para mantener un flujo de trabajo continuo y evitar bloqueos prolongados.

- Guía metodológica y estructuración: la IA fue útil para proponer esquemas de análisis de resultados, resúmenes comprensibles para audiencias no técnicas y recomendaciones de cómo comunicar los hallazgos desde una perspectiva de negocio.

- Redacción de la wiki. Particularmente la sección de Uso de la IA