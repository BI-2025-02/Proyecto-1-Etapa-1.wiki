# Proyecto 1 - Etapa 1

- Estudiante 1: Daniela Echavarria Yepes - 202111348
- Estudiante 2: Diego Alejandro Molano Roa - 202123015
- Estudiante 3: Juan Manuel Rodriguez Diaz - 202013372

## [1. Documentación del proceso de aprendizaje automático](wiki/Seccion-1)

## [2. Entendimiento y preparación de los datos](wiki/Seccion-2)

En esta fase se realizó un análisis exploratorio del dataset con el objetivo de conocer su tamaño, estructura, distribución de clases y principales características de los textos, lo cual permitió orientar la preparación y posterior modelado.

### 1. Exploración inicial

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

## [3. Modelado y evaluación](wiki/Seccion-3)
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

## [4. Resultados](wiki/Seccion-4)

### Descripción de los resultados Obtenidos

Entrenamos y comparamos tres modelos de clasificación de textos (Naive Bayes, Regresión Logística y Random Forest) sobre 2.424 documentos distribuidos en 3 clases. En el conjunto de prueba, Naive Bayes logró el mejor desempeño global, con Accuracy = 0.963 y F1-macro = 0.9614, mostrando además la mayor estabilidad en validación cruzada (F1-macro CV = 0.9710 ± 0.0040). Este comportamiento reduce errores críticos (falsos negativos) en la clase más difícil.

Resultados por modelo:

1. Naive Bayes 

Accuracy: 0.963
F1-macro: 0.9614
F1 por ODS: 1 = 0.955, 3 = 0.956, 4 = 0.973

Robustez en CV: 0.9710 ± 0.0040

- Fortaleza: es el modelo más consistente en la clase ODS 1 (Fin de la pobreza), la más crítica y difícil de identificar. Esto significa menos falsos negativos, es decir, menos voces de comunidades vulnerables que se pierden en el análisis. 

2. Regresión Logística

Accuracy: 0.961
F1-macro: 0.957
F1 por ODS: 1 = 0.939, 3 = 0.958, 4 = 0.973

AUC (separabilidad): micro ≈ 0.9967–0.9973; macro ≈ 0.9971–0.9976

- Fortaleza: ofrece una gran capacidad de separación entre clases (AUC > 0.99) y una excelente explicabilidad de coeficientes, lo que facilita auditar qué palabras o expresiones llevan a clasificar una opinión en cada ODS.
- Limitación: su desempeño en ODS 1 es más bajo, con recall menor, lo que significa un riesgo de omisión de casos vinculados a pobreza.

3. Random Forest

Accuracy: 0.959
F1-macro: 0.9543
F1 por ODS: 1 = 0.934, 3 = 0.956, 4 = 0.973

- Fortaleza: como modelo de ensamble, es robusto y detecta relaciones no lineales entre términos. Puede capturar interacciones que otros modelos lineales no ven.
- Limitación: presenta más falsos negativos en ODS 1, lo que implica que opiniones ciudadanas relevantes para la pobreza corren más riesgo de no ser detectadas.






## [5. Trabajo en equipo](Seccion-5)
