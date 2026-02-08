# Plataforma-educativa
# Plataforma Educativa (Firebase)

Esta versión moderniza el prototipo inicial y lo convierte en una base escalable con **Firebase Auth + Firestore**, separando frontend por páginas y módulos.

## ✅ Mejoras implementadas (MVP)

- Páginas separadas: `index.html`, `tutor.html`, `student.html`, `lessons.html`.
- Código separado por capas: `css/` y `js/` con módulos ES.
- UI responsive + modo oscuro + toasts visuales (sin `alert`).
- Registro/Login con Firebase y roles `tutor` / `estudiante`.
- Tutor:
  - perfil público,
  - crear cursos,
  - crear/editar/borrar lecciones,
  - estadísticas básicas de estudiantes y rating.
- Estudiante:
  - perfil con progreso,
  - historial de ejercicios,
  - metas,
  - rachas e insignias,
  - buscador de tutores con filtros,
  - calificar tutores.
- Ejercicios:
  - tipos `text`, `choice`, `tf`,
  - preguntas aleatorias del banco,
  - tiempo límite,
  - feedback con explicación de error,
  - dificultad progresiva por puntaje.
- Base técnica lista para escalar:
  - Firestore collections (`users`, `courses`, `lessons`, `questionBank`, `attempts`, etc.),
  - separación frontend/backend lógico mediante API de Firebase,
  - estructura preparada para agregar admin, notificaciones, analíticas, multi idioma y suscripciones.

## 🚀 Configuración rápida

1. Crea un proyecto Firebase.
2. Activa **Authentication (Email/Password)** y **Firestore**.
3. Reemplaza credenciales en `public/js/firebase-config.js`.
4. Sirve la carpeta `public` con cualquier servidor estático.

Ejemplo:

```bash
cd public
python -m http.server 5500
```

Abre `http://localhost:5500`.

## Siguientes pasos recomendados

- Reglas estrictas de Firestore por rol/permisos.
- Cloud Functions para moderación, reportes, analíticas y recomendaciones IA.
- Integrar chat en tiempo real y grupos de estudio con Firebase Realtime Database o Firestore + listeners.
- Añadir tests E2E (Playwright) y unit tests (Vitest/Jest).
