Welcome to the amerris-rpg wiki!

# 🛡️ Amerris RPG - DevLog #1: De Hábitos Reales a un RPG Funcional en la Web

### 📌 Resumen del Proyecto
**Amerris RPG** es un proyecto de gamificación que transforma métricas de la vida real (registro de peso, pasos diarios, hábitos de gimnasio, estudio y disciplina) en mecánicas jugables dentro de un RPG por turnos desarrollado en **Godot 4**. 

El objetivo es convertir la consistencia personal en recursos dentro del juego: la salud física se refleja en HP, el entrenamiento en poder de ataque y la caminata diaria en Puntos de Exploración.

---

## 🚀 Progreso y Hitos Alcanzados

### 1. Definición del Core Loop y Restricciones Técnicas
* **Arquitectura centralizada:** Se estableció una estructura clara integrando la lógica principal en `juego_principal.gd` para mantener el alcance acotado y funcional.
* **Normalización de código:** Se aplicaron buenas prácticas de nombrado en GDScript evitando caracteres especiales y tildes para garantizar compatibilidad multiplataforma.

### 2. Panel de Check-In Diario e Inserción de Datos
* **Interfaz de Registro:** Se diseñó un panel dinámico con validación de entradas (`LineEdit`) y casilleros (`CheckBox`) para ingresar peso, pasos y hábitos diarios.
* **Traducción de Hábitos a Stats:**
  * 🥗 **Nutrición:** Otorga recuperación/bonificación de HP.
  * 🏋️ **Gimnasio:** Incrementa de forma directa el daño base de Ataque.
  * 👟 **Pasos:** Otorga Puntos de Exploración (1 punto base diario + 1 punto extra por cada 5.000 pasos).

### 3. Mecánica de Exploración y Eventos por Turnos
* **Ajuste Fino de Consumo de Energía:** Se refinó la lógica de `_on_siguiente_pressed()` para que cada evento consuma 1 Punto de Exploración.
* **Bloqueo Operativo:** Si el jugador se queda sin puntos, el juego bloquea la exploración indicando que debe esperar al siguiente día o salir a caminar.
* **Sistema Aleatorio de Eventos:** Alternancia entre encuentros de combate por turnos y fuentes de curación mediante generación de números aleatorios.

### 4. Persistencia de Datos y Bitácora Local
* **Estructura JSON:** Se crearon las funciones `guardar_jornada()` y `cargar_historial()` para almacenar de forma persistente los registros diarios en `user://historial_habitos.json`.
* **Seguimiento Temporal:** Cada entrada captura la fecha actual (`YYYY-MM-DD`), peso, pasos y hábitos tildados para no perder el progreso al reiniciar el ejecutable (`F5`).

### 5. UI/UX y Refactorización
* **Interfaz Dinámica:** Se actualizó la función `actualizar_interfaz()` para mostrar en tiempo real la salud, el ataque acumulado y los puntos de exploración disponibles.
* **Ajuste de Disposición:** Reorganización de etiquetas en el editor 2D y compactación de textos (`HP | ATQ | PTS`) para evitar el solapamiento visual durante los combates.

### 6. Despliegue Web (HTML5) e Integración Continua
* **Exportación Web:** Configuración de plantillas de exportación en Godot 4 para compilación en HTML5 (`index.html`).
* **Publicación en itch.io:** Despliegue exitoso del archivo comprimido `.zip` ajustando el viewport embebido a $1152 \times 648$.
* **Control de Versiones:** Repositorio sincronizado y actualizado en GitHub.

---

## 📋 Próximos Pasos (Roadmap)

1. 📊 **Tracker de Métricas (Dashboard):** Implementar una pantalla visual dentro del juego para consultar el historial de peso, rachas (*streaks*) de hábitos y exportador a formato `.csv` (compatible con Excel).
2. ⚔️ **Profundización del Combate:** Crear escalado de enemigos según las rachas del jugador, habilidades especiales que consuman hábitos acumulados y drops/recompensas.
3. 📜 **Bitácora Mejorada:** Filtrado por colores/íconos de eventos en el log principal.