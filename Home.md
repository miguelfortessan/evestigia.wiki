**# eVestigia**

Plataforma de portafolios de aprendizaje electrónico con editor visual por bloques, capa social, ciclos de Lesson Study, analíticas formativas (heurística) a para el profesorado y asistentes de IA opcionales (locales con Ollama, no desplegados aún). Toda la aplicación vive en un único archivo app.py (Python + Flask + SQLite), pensada para ser fácil de desplegar y de adaptar.

**Software libre y de código abierto bajo Licencia MIT (ver LICENSE).**

El nombre eVestigia, proviene del latín vestigia —vestigios, huellas—: las marcas que el aprendizaje va dejando a su paso. Un portafolio es precisamente eso, el rastro visible del camino recorrido: lo que se ha explorado, reflexionado y comprendido. La e le añade su carácter digital.

# Características
* Editor por bloques: títulos, textos, imágenes, vídeo (YouTube/Vimeo), audio y documentos PDF en columnas personalizables.
* Portafolios y colecciones, con visibilidad privada / docentes / pública y exportación a PDF.
* Feedback docente con respuestas y avisos en la app y por correo.
* Comunidad: perfiles, conocidos y mensajería; grupos de trabajo.
* Lesson Study: ciclo completo modificable (objetivos, contenidos, ítems de observación, lección, evidencias, reflexión y discusiones) con exportación del ciclo a PDF (No implementado en su totalidad).
* Analíticas de aprendizaje individuales y formativas (no comparativas): completitud, participación, constancia, tendencia, riesgo de abandono, etc., con saturación suave para evitar el efecto techo. 
* Asistentes de IA opcionales para el profesorado (feedback y análisis de entradas): funcionan con Ollama en local (los datos no salen del servidor) u otras APIs; con ejemplos few-shot subibles. 
* Administración: usuarios, asignaturas, apariencia (tema), correo, cuotas, copias de seguridad (descarga y restauración) y cifrado en reposo del chat.