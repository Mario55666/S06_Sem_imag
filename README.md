# Calibrador Semiótico Grupal · v3.0 PWA

> Herramienta de auditoría semiótica colaborativa para aulas universitarias. Diseñada como actividad de aprendizaje grupal basada en el **Esquema Tensivo de Zilberberg** y el **Modelo Actancial de Greimas**, aplicados al análisis de campañas publicitarias reales de cuatro sectores económicos peruanos.

---

## Descripción general

El Calibrador Semiótico Grupal es una **Progressive Web App (PWA) de archivo único** (`index.html`) que guía a grupos de estudiantes a través de seis fases de análisis semiótico. Cada grupo recibe una campaña publicitaria en estado "descalibrado" y debe aplicar dos marcos teóricos para diagnosticarla, deliberar decisiones, registrar disensos y preparar una intervención de plenario para contrastarla con los otros grupos.

La herramienta no da respuestas directas: **valida o rechaza** las hipótesis del grupo para forzar la reformulación y el debate.

---

## Contexto pedagógico

| Parámetro | Valor |
|---|---|
| **Curso** | Semiótica de la Imagen · Trabajo grupal |
| **Duración total** | 90 minutos |
| **Modalidad** | Grupos de 3 a 5 integrantes |
| **Nivel** | Universitario (pregrado) |
| **Cierre** | Plenario comparativo con tarjeta imprimible |

### Fundamentos teóricos

**Esquema Tensivo de Zilberberg**
Dos ejes continuos organizan toda comunicación visual: el eje vertical de **Intensidad** (fuerza sensible, impacto emocional) y el eje horizontal de **Extensión** (alcance cuantitativo, masividad). La intersección de ambos define cuatro cuadrantes estratégicos:

| Cuadrante | Intensidad | Extensión |
|---|---|---|
| Emocional Nicho | Alta | Baja |
| Emocional Masivo | Alta | Alta |
| Mantenimiento | Baja | Baja |
| Informativo Masivo | Baja | Alta |

**Modelo Actancial de Greimas**
Seis roles narrativos estructuran todo relato publicitario distribuidos en tres ejes:

- **Eje del Deseo:** Sujeto ↔ Objeto
- **Eje del Poder:** Ayudante ↔ Oponente
- **Eje del Saber:** Destinador ↔ Destinatario

---

## Sectores analizados

Cada grupo selecciona uno de los cuatro módulos de campaña:

| ID | Sector | Marca | Cuadrante objetivo |
|---|---|---|---|
| `casino` | Apuestas deportivas | 1xBET | Emocional Nicho |
| `banco` | Depósito a Plazo Fijo | Confianza (DPF 5.5%) | Informativo Masivo |
| `farmacia` | Cadena retail de salud | Inkafarma | Emocional Masivo |
| `tech` | Equipos de audio | Mesajil / Creative SBS E2900 | Mantenimiento |

---

## Roles del grupo

| Rol | Función |
|---|---|
| **Coordinador/a** | Modera el tiempo y la participación |
| **Analista Tensivo/a** | Lidera la Fase 2 (calibración) |
| **Analista Actancial** | Lidera la Fase 3 (actantes) |
| **Auditor/a Crítico/a** | Cuestiona decisiones, registra disensos |
| **Redactor/a** | Lidera el informe *(solo en grupos de 5)* |

---

## Fases de la actividad

### Fase 0 · Briefing
Presentación del marco teórico, instrucciones generales y **módulo de identificación** del grupo (nombre, sección, integrantes con roles y códigos universitarios).

### Fase 1 · Selección de sector *(~10 min)*
El grupo elige una de las cuatro tarjetas de sector. Cada tarjeta muestra un código QR estilizado, el nombre de la marca y una miniatura flotante de la campaña. Los sectores ya completados muestran un overlay "Misión cumplida" y quedan bloqueados hasta ser re-auditados.

### Fase 2 · Calibración Tensiva *(~20 min)*
El **Analista Tensivo** interactúa con:
- Un visor de la campaña en estado "descalibrado" (filtros CSS que distorsionan la imagen).
- Un diagrama tensivo interactivo donde un punto naranja se posiciona según los botones de Intensidad (Alta/Baja) y Extensión (Alta/Baja).
- La imagen se "repara" visualmente cuando la calibración es correcta.

El grupo registra justificación, consenso y disensos antes de continuar.

> **Pausa de meta-cognición** — Antes de pasar a Fase 3, un modal guiado en tres pasos pide al grupo observar el Eje del Poder, debatir 1 minuto (con barra de cuenta regresiva de 60 s) y registrar una hipótesis grupal. La hipótesis se recupera automáticamente en el informe final para ser contrastada.

### Fase 3 · Modelo Actancial *(~20 min)*
El **Analista Actancial** distribuye los actantes mediante **arrastrar y soltar** desde el pool hacia los seis casilleros del diagrama de Greimas. Los actantes son específicos para cada sector (p. ej., para Banco: *"La inflación"* → Oponente). El grupo justifica cada decisión y registra disensos.

### Fase 4 · Informe de diagnóstico *(~20 min)*
Informe automático generado con:
- Datos del grupo y folio único.
- Posición tensiva obtenida vs. cuadrante objetivo.
- Modelo actancial completo.
- Justificaciones y disensos de ambas fases.
- Diagnóstico y recomendación generados dinámicamente.
- **Campo de meta-cognición final:** `¿La hipótesis inicial fue correcta? ¿Qué reveló el modelo actancial que el grupo no había visto antes?`

Una vez respondida la meta-cognición (≥ 10 caracteres), aparece una **leyenda secuencial animada** con tres pasos obligatorios antes de continuar:
1. Descargar el CSV completo
2. Imprimir el informe en PDF
3. Pasar al siguiente sector o a la Tarjeta de plenario

### Fase 5 · Tarjeta de plenario *(~20 min)*
Cada grupo redacta su tarjeta de plenario con:
- **Hallazgo clave** de la auditoría.
- **Contraste** con otro sector del aula.
- **Propuesta de mejora** para la campaña.
- **Pregunta** para debatir con toda la clase.

La tarjeta se puede imprimir o descargar como CSV para proyectarla en el plenario comparativo final.

---

## Salidas del sistema

| Salida | Formato | Contenido |
|---|---|---|
| **CSV de informe** | `.csv` UTF-8 | Todos los campos de las fases 2, 3 y 4 + meta-cognición |
| **CSV de plenario** | `.csv` UTF-8 | Los cuatro campos de la tarjeta de plenario |
| **Informe PDF** | `.pdf` A4 | Informe completo listo para imprimir (vía `html2pdf.js`) |
| **Tarjeta de plenario** | Ventana imprimible | Tarjeta con diseño para pegar en la pared del aula |

---

## Estructura técnica

```
index_semifinal.html       ← Archivo único autocontenido (PWA)
```

El proyecto es una **single-file PWA** sin dependencias locales ni servidor. Todas las librerías se cargan desde CDN:

| Librería / Fuente | Uso |
|---|---|
| `html2pdf.js` (cdnjs) | Generación de PDF del informe |
| Google Fonts · Syne | Tipografía display / titulares |
| Google Fonts · DM Sans | Tipografía de cuerpo |
| Google Fonts · DM Mono | Tipografía monoespaciada / etiquetas |
| Google Fonts · Bebas Neue | Tipografía de impacto |

El manifiesto PWA está embebido en base64 directamente en el `<link rel="manifest">`, lo que permite instalar la app en dispositivos móviles sin servidor.

### Estado de la aplicación (`appState`)

Todo el estado de la sesión se mantiene en memoria (objeto `appState`). Al iniciar una nueva sesión, el `localStorage` se limpia para evitar que datos de sesiones anteriores afecten el estado de las tarjetas de sector.

```js
appState = {
  grupo: { nombre, numero, seccion, miembros[] },
  sector: String,           // id del sector activo
  completed: [],            // sectores auditados en la sesión actual
  tension: { intensidad, extension, justificacion, consenso, disenso },
  actantes: { sujeto, objeto, destinador, destinatario, ayudante, oponente,
              justificacion, disenso },
  hypothesis: String,       // hipótesis registrada en el modal (Fase 2→3)
  meta: String,             // respuesta de meta-cognición (Fase 4)
  plenario: { claim, contrast, proposal, question },
  csvDescargado: Boolean,
  startTime: Number
}
```

---

## Uso en clase

### Paso a paso para el docente

1. **Compartir el archivo** — Subir `index_semifinal.html` a un aula virtual, Google Drive o repositorio y compartir el enlace directo. No requiere servidor.
2. **Formar grupos** — 3 a 5 integrantes. Asignar roles antes de abrir la app.
3. **Cada grupo abre la app** — En un dispositivo por grupo (laptop o tablet recomendada).
4. **Completar las fases** — La app guía la secuencia. No se puede avanzar a Fase 5 hasta responder la meta-cognición.
5. **Exportar** — Cada grupo descarga su CSV e imprime el informe antes de ir al plenario.
6. **Plenario** — Proyectar o pegar las tarjetas en la pared. Contrastar los cuatro sectores.

### Modo Demo (docente)

Un botón oculto en la esquina inferior izquierda (ícono pequeño, visible solo al pasar el cursor) rellena automáticamente el caso modelo **Banco · Confianza** con respuestas de ejemplo y lleva directamente al informe. Útil para demostrar el flujo completo en clase antes de que los grupos empiecen.

---

## Comportamiento de "Misión cumplida"

El overlay de **Misión cumplida** en la tarjeta de sector se activa **únicamente** cuando el estudiante:

1. Navega al informe del sector (Fase 4).
2. Responde el campo de meta-cognición con al menos 10 caracteres.
3. El sistema ejecuta `checkMetaGating()` → detecta `filled = true` → llama a `markSectorCompleted(id)`.

Al re-auditar un sector, el overlay desaparece y el sector sale de la lista de completados hasta que el nuevo ciclo de meta-cognición sea respondido.

---

## Responsive y accesibilidad

- Diseño **mobile-first**. Probado en 375 px (iPhone SE) y 1280 px+.
- Targets táctiles ≥ 44 × 44 px en todos los botones.
- Textos mínimos: 12 px (etiquetas), 15 px (cuerpo), 14 px (botones).
- Focus rings visibles para navegación por teclado (`:focus-visible`).
- `prefers-reduced-motion` respetado globalmente.
- Atributos `alt` en todas las imágenes; `aria-label` en botones de ícono.

---

## Créditos

Diseñado y desarrollado para el curso **Semiótica de la Imagen** — educación universitaria de pregrado en diseño y comunicación. Basado en los marcos teóricos de **Claude Zilberberg** (Semiótica Tensiva) y **Algirdas Julien Greimas** (Modelo Actancial).

---

## Licencia

Uso educativo. Prohibida la redistribución comercial sin autorización expresa del autor.
