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

***
## 4. Resultados

### Descripción de los resultados Obtenidos

**1. Naive Bayes**

- Accuracy: 0.965

- F1-macro: 0.9631

- F1 por clase (ODS):

- ODS 1 = 0.955 (recall = 0.950)

- ODS 3 = 0.959 (recall = 0.978)

- ODS 4 = 0.975 (recall = 0.961)

**Fortaleza:** mejor desempeño en la clase crítica ODS 1, con recall más alto que los otros modelos.

**Limitación:** al ser lineal, tiene menor capacidad para capturar interacciones complejas que Random Forest.

**2. Random Forest**

- Accuracy: 0.965

- F1-macro: 0.9612

- F1 por clase (ODS):

- ODS 1 = 0.944 (recall = 0.921)

- ODS 3 = 0.962 (recall = 0.978)

- ODS 4 = 0.978 (recall = 0.976)

**Fortaleza:** robusto, captura relaciones no lineales y ofrece desempeño global muy cercano al de Naive Bayes.

**Limitación:** su recall en ODS 1 es significativamente más bajo, generando más falsos negativos en la clase prioritaria.

**3. Regresión Logística**

- Accuracy: 0.963

- F1-macro: 0.9586

- F1 por clase (ODS):

- ODS 1 = 0.939 (recall = 0.911)

- ODS 3 = 0.961 (recall = 0.966)

- ODS 4 = 0.976 (recall = 0.985)

**Fortaleza:** excelente capacidad de separación entre clases (AUC > 0.99) y alta interpretabilidad.

**Limitación:** el recall en ODS 1 es el más bajo de los tres modelos, aumentando el riesgo de omitir textos vinculados a pobreza.

Teniendo en cuenta los anteriores resultados se elige Naive Bayes como modelo principal porque:

- Minimiza falsos negativos en ODS 1 (Fin de la pobreza), la clase más relevante para la organización.

- Mantiene un rendimiento global sobresaliente (Accuracy = 0.965, F1-macro = 0.9631), incluso por encima de Random Forest.

- Es un modelo simple, estable y eficiente para clasificación de texto, lo que facilita su implementación y mantenimiento en entornos productivos.

- Asegura que menos casos críticos queden invisibilizados, alineando el análisis con la misión social de la organización.

### Palabras identificadas
#### Logistic Regression
- Clase 1: pobreza, pobre, ingreso, hogar, social, privación, protección social, protección, transferencia, nino, tasa pobreza, pobreza infantil, empleo, crecimiento, umbral 

- Clase 3: salud, atencion, medico, paciente, enfermedad, sanitario, mental, hospital, tratamiento, servicio, mortalidad, atención primario, alcohol, salud mental, medicamento 

- Clase 4: educacion, escuela, estudiante, educativo, docente, aprendizaje, escolar, alumno, profesor, ensenanza, maestro, habilidad, evaluacion, formación, superior

### Naive Bayes
- Clase 1: pobreza, pobre, ingreso, hogar, nino, país, social, tasa, infantil, persona, tasa pobreza, pobreza infantil, crecimiento, vivir, reducir

- Clase 3: salud, atencion, servicio, paciente, medico, mental, enfermedad, sanitario, país, atencion primario, salud mental, sistema, persona, primario, tratamiento

- Clase 4: escuela, educacion, estudiante, docente, aprendizaje, educativo, escolar, alumno, sistema, evaluacion, nivel, ensenanza, programa, ocde, ano

### Random Forest
Se presentaron problemas para procesar los features importantes por clase al no ser una función nativa del modelo. Estas son las features globales:

pobreza, salud, escuela, educacion, estudiante, pobre, atencion, ingreso, educativo, aprendizaje, escolar ,paciente: 0.0118
hogar, enfermedad, medico, docente, alumno, ensenanza, sanitario, hospital, maestro, tasa pobreza, servicio, tratamiento, atencion primario, profesor, formacion, mental, nino, pobreza infantil

### Análisis de las palabras y estrategias recomendadas

### Datos de prueba

### Video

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

- Daniela: 
- Diego: 
- Juan Manuel: 
Los tres integrantes demostraron entendimiento del problema y proactividad en el desarrollo de las soluciones.
