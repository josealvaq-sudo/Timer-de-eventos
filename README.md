## 📅 Mis Eventos - Timeline Tracker

Una aplicación web ligera y minimalista para realizar el seguimiento de fechas importantes, cumpleaños y eventos especiales. Diseñada con un enfoque estético "clean" y soporte nativo para modo oscuro.
 
 https://josealvaq-sudo.github.io/Timer-de-eventos/
 
## ✨ Características

- **Seguimiento de Eventos:** Visualiza cuántos días faltan para un evento o cuánto tiempo ha pasado desde que ocurrió.
- **Eventos Anuales:** Opción para eventos recurrentes (como cumpleaños o aniversarios) que se recalculan automáticamente cada año.
- **Barra de Progreso Dinámica:** Indicadores visuales que muestran la proximidad del evento.
- **Importar/Exportar JSON:** Sistema de respaldo completo para mover tus datos entre dispositivos sin necesidad de una base de datos externa.
- **Modo Oscuro Automático:** La interfaz se adapta a la configuración de tu sistema.
- **Almacenamiento Local:** Los eventos se guardan de forma segura en el `localStorage` de tu navegador.

## 🚀 Instalación Rápida

No requiere instalación, servidores ni dependencias complejas. 

1. Clona este repositorio o descarga el archivo `index.html`.
2. Abre `index.html` en cualquier navegador moderno.

## 🛠️ Tecnologías utilizadas

- **HTML5 & CSS3:** Estructura y diseño con variables CSS para el soporte de temas.
- **JavaScript (Vanilla):** Lógica de cálculo de fechas, persistencia de datos y gestión de archivos JSON.
- **Google Fonts:** Tipografías 'DM Serif Display' y 'DM Sans'.
- **Tabler Icons:** Iconografía vectorial minimalista.

## 📂 Formato de Respaldo (JSON)

El sistema de exportación genera un archivo `.json` con la siguiente estructura:

```json
{
  "version": 2,
  "exportedAt": "2026-05-14T10:30:00.000Z",
  "events": [
    {
      "id": 1715682000000,
      "name": "Cumpleaños de Ana",
      "annual": true,
      "month": 5,
      "day": 20
    }
  ]
}
