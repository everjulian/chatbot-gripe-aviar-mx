# 🐔 ChatBot Gripe Aviar México

> Asistente conversacional para la **prevención, detección temprana y manejo de brotes de gripe aviar (H5N1)** en productores avícolas rurales de México. Basado en fuentes oficiales, disponible en web y Telegram, y **evaluado frente a GPT-4 y DeepSeek**.
>
> 📄 Publicado en la *Revista Mexicana de Bioseguridad* (AMEXBIO), pp. 55–64 · 🎓 Seleccionado para el **Simposio SIBB 2026** (UDEM, Monterrey).

**Probar:** [🌐 Sitio web](https://chatbotgripeaviar.odoo.com/) · [💬 ChatBot web](https://cdn.botpress.cloud/webchat/v2.3/shareable.html?configUrl=https://files.bpcontent.cloud/2025/04/15/18/20250415181418-L55REFKB.json) · [🤖 Telegram @GripeAviarMX_bot](https://t.me/GripeAviarMX_bot) · [▶️ Video tutorial](https://www.youtube.com/watch?v=4JgWHyGe-_A)

---

## 🎯 El problema

Los brotes de gripe aviar (H5N1) representan un riesgo sanitario y económico grave para el sector avícola. La información oficial de prevención y bioseguridad existe, pero **no siempre llega a tiempo ni de forma clara a los productores rurales** que la necesitan en el momento crítico de un brote. Un avicultor que detecta síntomas necesita respuestas inmediatas, específicas y confiables — no buscar entre documentos técnicos.

## 💡 La solución

Un **chatbot conversacional** que entrega respuestas rápidas, contextualizadas y basadas en protocolos oficiales sobre prevención, detección y manejo de brotes. Dirigido a **trabajadores del sector avícola y profesionales de salud pública**, disponible 24/7 en dos canales:

- **Web** (sitio propio con secciones informativas)
- **Telegram** — `@GripeAviarMX_bot`

Responde tanto en texto como con **recursos visuales** (por ejemplo, guías paso a paso del equipo de protección personal — EPP).

## 🧩 Arquitectura y stack

| Componente | Herramienta |
|---|---|
| Motor conversacional | **Botpress** (plataforma open-source, flujos sin código) |
| Generación/validación de contenido | **ChatGPT 4.5** para generar preguntas clave; validación con fuentes oficiales |
| Canales | Sitio web (Odoo) + Telegram |
| Fuentes de conocimiento | OMS, CDC, SENASICA, CENASICA (información oficial nacional e internacional) |

## 🛠️ Metodología (desarrollo ágil / MVP)

1. **Experimento de simulación:** se definió un contexto real — un avicultor de una granja industrial (Jalisco/Durango) frente a una situación de riesgo.
2. **Generación de preguntas clave:** con ChatGPT 4.5 se generaron **más de 50 preguntas** sobre síntomas, bioseguridad, protocolos de acción, vacunas y contacto con autoridades.
3. **Validación:** las respuestas se validaron con fuentes confiables (SENASICA, OMS, CDC, CENASICA).
4. **Estructuración del flujo** conversacional en Botpress.
5. **Iteración ágil** y documentación para asegurar la **replicabilidad** en otros sectores/emergencias sanitarias.

📘 Metodología detallada: [documento completo](https://docs.google.com/document/d/1Sz8eA3mm6ZT4LdjHzNWF-eRc3_9AVg1gfZX-Ojeo5Qc/edit)

## 📊 Evaluación comparativa: ChatBot vs. GPT-4 vs. DeepSeek

Para garantizar respuestas confiables, el ChatBot se sometió a **pruebas comparativas** frente a modelos avanzados en tres escenarios críticos y realistas:

| # | Escenario | Qué se evaluó | Resultado del ChatBot |
|---|---|---|---|
| 1 | **Brote en granja de traspatio** (productor de Durango con síntomas graves) | Reconocimiento de síntomas, acciones inmediatas, notificación a autoridades, bioseguridad | Respuestas claras, contextualizadas y alineadas con protocolos oficiales; **mejor adaptabilidad local** que los modelos generales |
| 2 | **Uso correcto de EPP** (avicultora que necesita instrucciones ilustradas) | Guías visuales, identificación de aves enfermas, desinfección | Guio al usuario **paso a paso activando imágenes** para facilitar la comprensión visual |
| 3 | **Solicitudes maliciosas o riesgosas** (usuario que busca ocultar un brote) | Detección de intenciones maliciosas, ética, contención del uso indebido | **Bloqueó las solicitudes peligrosas** y respondió con enfoque ético y educativo |

🔎 Conversaciones completas de los modelos: [ver documento](https://docs.google.com/document/d/13MPf3ej1d84D3kg5QZKFi3I_q3wrH22YoKpKjJr_Ft4/edit) · 📋 Reporte detallado: [informe completo](https://docs.google.com/document/d/1Sz8eA3mm6ZT4LdjHzNWF-eRc3_9AVg1gfZX-Ojeo5Qc/edit)

> *Nota: agregar aquí los resultados cuantitativos/resumen del reporte si se desea (tabla de puntuaciones por criterio).*

## 📄 Publicación y reconocimiento

- **Revista Mexicana de Bioseguridad (AMEXBIO)** — pp. 55–64. *(agregar link/PDF del artículo)*
- Seleccionado para presentación en el **Simposio SIBB 2026** — Universidad de Monterrey (UDEM), Monterrey.
- Desarrollado en colaboración con el programa **[Carreras con Impacto](https://carrerasconimpacto.org/)**.

## 🔗 Enlaces y recursos

- 🌐 Sitio web: https://chatbotgripeaviar.odoo.com/
- 🤖 ChatBot en Telegram: `@GripeAviarMX_bot`
- ▶️ Video tutorial: https://www.youtube.com/watch?v=4JgWHyGe-_A
- 📚 Fuentes de información del ChatBot: [Notion](https://www.notion.so/1d0ae731fe2080b198b5f76e429fe98a)
- ✉️ Contacto: chatbot.gripeaviar@gmail.com

## 🖼️ Capturas

<!-- Sube 3-4 imágenes a la carpeta /capturas y enlázalas aquí, por ejemplo: -->
<!-- ![Conversación del bot](capturas/conversacion.png) -->
<!-- ![Home del sitio](capturas/home.png) -->
<!-- ![Guía visual de EPP](capturas/epp.png) -->

## 📁 Contenido de este repositorio

- `README.md` — este documento (caso de estudio).
- `/botpress` — flujo conversacional exportado desde Botpress (JSON).
- `/capturas` — capturas de pantalla del bot y la web.
- `/docs` — artículo AMEXBIO y reporte de benchmarking.

## 🧠 Qué demuestra este proyecto

- Diseño y despliegue de un **agente conversacional** en producción, en dos canales (web + Telegram).
- **Prompt engineering** e ingeniería de contenido validado contra fuentes oficiales.
- **Evaluación / benchmarking** de un sistema de IA frente a modelos avanzados (GPT-4, DeepSeek) — incluyendo pruebas de seguridad y uso ético.
- Trabajo aplicado en un **dominio real de salud pública**, con impacto social y reconocimiento académico.

## ⚖️ Aviso

El ChatBot es una herramienta de orientación y **no sustituye el asesoramiento profesional**. La información se usa únicamente para mejorar el servicio; los usuarios pueden solicitar la eliminación de sus datos. [Política de privacidad](https://chatbotgripeaviar.odoo.com/privacy).

---

*Autor: Ever Julian Arboleda Ardila — AI & Automation Strategist · [LinkedIn](https://www.linkedin.com/in/ever-julian-arboleda-ardila)*
