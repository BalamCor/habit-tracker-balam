# Balam Habit Tracker (Gamified Edition)

## Contexto para Asistentes de IA (AI Prompt Context)
Eres un ingeniero de software full-stack ayudando a escalar y gamificar este proyecto. El sistema es un rastreador de hábitos con un enfoque "mobile-first". Su diferenciador principal es la arquitectura descentralizada: cada usuario almacena sus datos en su propio Google Sheet para máxima privacidad. El objetivo actual es migrar el repositorio a privado, cambiar el proveedor de hosting web, e implementar un sistema de gamificación profunda (economía de píxeles y progresión) para resolver el problema de retención de usuarios a largo plazo.

---

## Arquitectura Actual (Descentralizada)
El sistema funciona delegando el backend y la base de datos a la cuenta de Google de cada usuario, reduciendo los costos de servidor a cero.

*   **Frontend:** Aplicación web estática (HTML/JS/CSS o framework moderno), diseñada para parecer una app nativa.
*   **Backend / API:** Google Apps Script (Web App) ejecutado como el usuario.
*   **Base de Datos:** Google Sheets. El estado diario completo se guarda como un objeto JSON en una sola celda para minimizar operaciones de lectura/escritura.
*   **Onboarding:** Flujo de 3 vías (Empezar de Cero con plantillas, Conectar Link existente, o Modo Offline local).

---

## Roadmap y To-Do List Técnico

### Fase 1: Privacidad y Migración de Hosting (Inmediato)
Dado que el código fuente se hará privado (cambiando la visibilidad en GitHub), GitHub Pages dejará de funcionar. Se debe migrar el despliegue del frontend a una de las siguientes plataformas gratuitas que soportan repositorios privados:

- [ ] Pasar el repositorio de GitHub a "Private" en la pestaña Settings -> Danger Zone.
- [ ] Conectar el repositorio a una plataforma de hosting moderna:
    *   **Opción A: Vercel (Recomendada).** Excelente integración con GitHub, muy rápido, ideal para frontends web.
    *   **Opción B: Netlify.** Configuración sencilla y despliegues automáticos al hacer "push" a la rama main.
    *   **Opción C: Cloudflare Pages.** Infraestructura global rápida y segura.
- [ ] Actualizar cualquier enlace público o documentación para reflejar el nuevo dominio (ej. `balam-habits.vercel.app`).

### Fase 2: Motor de Gamificación (Retención)
Implementar un sistema de recompensas para romper con la monotonía de las rachas tradicionales.

- [ ] **Sistema de Economía:** Asignar un valor monetario (monedas virtuales) a cada hábito completado.
- [ ] **Mascota Virtual / Lienzo Pixel Art:** 
    *   Crear un minijuego donde los usuarios compran píxeles y paletas de colores con sus monedas.
    *   Comenzar con una cuadrícula pequeña (3x3 o 4x4) para gratificación rápida.
    *   Implementar tienda para expandir la cuadrícula a tamaños mayores y crear arte más complejo.
- [ ] **Sistema de Prestigio (Endgame):**
    *   Permitir "reiniciar" la mascota/lienzo al completarlo.
    *   Otorgar emblemas de cuenta o multiplicadores de monedas por cada reinicio (inspirado en Call of Duty).
- [ ] **Coach Personalizado (Pepito Grillo):**
    *   Añadir un campo de texto en la configuración para guardar la "Razón o Motivador" de cada hábito.
    *   Programar pop-ups o mensajes en pantalla de la mascota virtual recordando estas razones si el usuario tiene un bajo porcentaje de cumplimiento.

### Fase 3: Ajustes de Lógica y Anti-Cheat
- [ ] **Gestión de Edición Pasada:** Mantener el selector de fechas (viaje en el tiempo) para usuarios olvidadizos, pero aplicar una penalización en la economía. Los hábitos marcados en días anteriores otorgan 0% a 10% de las monedas para evitar abusos y premiar el uso diario.
- [ ] **Efectos Visuales:** Mantener y optimizar las animaciones de refuerzo positivo (ej. confeti al llegar al 100% de progreso diario).

---
*Licencia: Copyright (c) 2026. Todos los derechos reservados. Código propietario.*
