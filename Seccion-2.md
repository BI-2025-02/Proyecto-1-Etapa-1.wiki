# Sección 2. Entendimiento y preparación de datos

## Entendimiento
Para este proyecto se utilizaron los datos [Datos_proyecto.xlsx](url) en la fase de entrenamiento y pruebas. Estos son un fragmento del dataset [OSDG Community Dataset](https://osdg.ai/news/New-release-of-OSDG-Community-dataset).

Los datos consisten de 2424 textos en lenguaje natural de la opinión de múltiples ciudadanos de los Objetivo de Desarrollo Sostenible (ODS). Cada dato está acompañado de su respectiva etiqueta, un entero que corresponde a que ODS tiene relación dicho texto. Se manejan tres ODS para la clasificación:
- (1) Fin de la pobreza
- (3) Salud y bienestar
- (4) Educación de calidad

Estos son ejemplos de textos sin procesar:
- ODS 1:

_De los gráficos se puede ver que el 73,4 por ciento de los niños no están privados en absoluto en uno de estos tres dominios, mientras que el 1,9 por ciento de los niños están privados simultáneamente en los tres. Aproximadamente el 3,5 por ciento de los niños belgas están privados de ocio y educación solo frente al 11 por ciento en la comunidad únicamente. Existen privaciones superpuestas en ocio y comunidad para el 1,5 por ciento, en educación y comunidad para el 1,3 por ciento, y en ocio y educación para el 3,5 por ciento. En general, podemos concluir que relativamente pocos de los niños que viven en Bélgica se enfrentan a múltiples privaciones superpuestas mientras que, para aquellos que sufren privaciones, predomina la privación en el ámbito comunitario._

- ODS 3:

_En los países de la OCDE se tiende a pasar de los cursos obligatorios a los optativos, abiertos a estudiantes de distintas facultades y escuelas. Este planteamiento facilita la formación de equipos de estudiantes con distintas formaciones e intereses. El trabajo en equipos interdisciplinares permite a los individuos concentrarse en lo que mejor saben y les gusta y, al mismo tiempo, familiarizarse con nuevos conocimientos que pueden asociarse a una nueva forma de resolver un problema o crear un nuevo producto o servicio. No está claro hasta qué punto estos cursos utilizan métodos pedagógicos creativos y se adaptan a las necesidades de los estudiantes de grado, postgrado y licenciatura._

- ODS 4:

_"Aprendizaje" y "educación" se consideran sinónimos de escolarización formal. Las organizaciones auxiliares, como las editoriales de educación, las juntas examinadoras y las organizaciones de formación de docentes, se consideran extensiones de los acuerdos establecidos por los gobiernos. Este marco de comprensión se ha vuelto cada vez más inadecuado._


Se puede observar en los ejemplos que se tienen amplios rangos de longitud de los datos. Esto se observa mejor en la siguiente gráfica de distrbución de longitudes, con el mínimo de caractéres 303, el máximo 1492 y en promedio 683 caractéres.

<img width="466" height="315" alt="image" src="https://github.com/user-attachments/assets/874e2fd3-ae60-428a-95df-d1a00401f901" />

Analizando a 

## Preparación

