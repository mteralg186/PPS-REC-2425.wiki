# 🎯 Objetivo del Proyecto

Crear una aplicación web educativa donde **profesores** puedan gestionar **clases, alumnos y exámenes tipo test**, y los **alumnos** puedan realizar esos exámenes dentro de un tiempo determinado, recibiendo la **evaluación automáticamente**.

El desarrollo de esta aplicación se basará en **historias de usuario**, simulando una metodología ágil centrada en el usuario final.

---

# 🧑‍💼 Roles del Sistema

- **Administrador (opcional):** Puede ver estadísticas generales, administrar profesores y supervisar el sistema.  
- **Profesor:** Puede crear clases, gestionar alumnos, diseñar tests y asignarlos como exámenes.  
- **Alumno:** Puede acceder a sus clases, realizar exámenes asignados y consultar sus resultados.

---

# 📄 Historias de Usuario

## 🧑‍🏫 Profesor

### [US01] Crear clase  
Como profesor quiero crear una clase para poder agrupar a mis alumnos en un curso concreto.

### [US02] Registrar alumnos  
Como profesor quiero registrar alumnos (o generar códigos de acceso) para que puedan entrar en mi clase.

### [US03] Crear test tipo examen  
Como profesor quiero crear un test con preguntas de opción múltiple para evaluaciones automáticas.

### [US04] Asignar test a clases o alumnos concretos  
Como profesor quiero asignar tests a toda una clase o a alumnos individuales, para tener flexibilidad en la evaluación.

### [US05] Definir tiempo de disponibilidad  
Como profesor quiero definir un rango de fechas y horas en el que el examen estará disponible.

### [US06] Consultar resultados de los alumnos  
Como profesor quiero ver los resultados de los tests realizados para evaluar el rendimiento de mis alumnos.

### [US07] Editar o eliminar tests y clases  
Como profesor quiero poder editar o eliminar tests o clases ya creados por si me he equivocado o necesito actualizarlos.

---

## 🎓 Alumno

### [US08] Registrarse con código de clase  
Como alumno quiero unirme a una clase con un código para estar vinculado a mi profesor y sus evaluaciones.

### [US09] Acceder a mis exámenes activos  
Como alumno quiero ver los tests que tengo disponibles según su fecha de inicio y fin.

### [US10] Realizar test con límite de tiempo  
Como alumno quiero hacer un examen dentro del tiempo establecido para cumplir con las condiciones del profesor.

### [US11] Ver mis resultados  
Como alumno quiero poder ver mis resultados y respuestas corregidas al finalizar el examen.

---

## 💡 Posibles Extensiones Interesantes

### [US12] Banco de preguntas reutilizable  
Como profesor quiero guardar preguntas en un banco para reutilizarlas en múltiples tests.

### [US13] Estadísticas automáticas  
Como profesor quiero ver estadísticas generales por clase o test (media, desviación, preguntas más falladas...).

### [US14] Feedback automático  
Como alumno quiero recibir comentarios en las preguntas que he fallado para poder aprender de mis errores.

### [US15] Notificaciones  
Como alumno quiero recibir un aviso cuando se me asigne un nuevo examen.

### [US16] Exportar resultados  
Como profesor quiero poder exportar los resultados en CSV o PDF para archivarlos o compartirlos.
