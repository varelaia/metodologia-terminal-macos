---
name: metodologia-terminal-macos
description: "Instrucciones metodológicas y scripts interactivos para configurar, optimizar y asegurar la terminal en macOS (CPMAI + Premortem Gates)."
---

# Metodología de Terminal macOS (CPMAI + Premortem)

Esta skill contiene las directrices metodológicas de Varela y los scripts de automatización para estructurar y mantener un entorno de desarrollo eficiente, seguro y optimizado en macOS.

---

## 1. Estructura de la Skill

La skill está distribuida de la siguiente manera en este repositorio:
*   `SKILL.md` (Este archivo): Define los metadatos y objetivos metodológicos cargables por agentes.
*   `scripts/`: Contiene los scripts interactivos ejecutables con gates de seguridad.
    - [instalar_entorno.sh](file:///Users/yarelyvarela/Code/metodologia-terminal-macos/scripts/instalar_entorno.sh) (Aprovisionamiento del entorno macOS).
    - [optimizar_equipo.sh](file:///Users/yarelyvarela/Code/metodologia-terminal-macos/scripts/optimizar_equipo.sh) (Optimizador con Premortem Gate).
*   `docs/`: Documentación teórica, manuales y auditorías de referencia.
    - [manual_terminal_antigravity.txt](file:///Users/yarelyvarela/Code/metodologia-terminal-macos/docs/manual_terminal_antigravity.txt) (Manual Técnico/Operativo).
    - [falsabilidad_premortem_terminal.md](file:///Users/yarelyvarela/Code/metodologia-terminal-macos/docs/falsabilidad_premortem_terminal.md) (Análisis de riesgos).
    - [doctrina_varela_puntualizada.md](file:///Users/yarelyvarela/Code/metodologia-terminal-macos/docs/doctrina_varela_puntualizada.md) (Decálogo CPMAI).
    - [auditoria_software_recomendado.md](file:///Users/yarelyvarela/Code/metodologia-terminal-macos/docs/auditoria_software_recomendado.md) (Diagnóstico de software).
    - [investigacion_mejoras_avanzadas.md](file:///Users/yarelyvarela/Code/metodologia-terminal-macos/docs/investigacion_mejoras_avanzadas.md) (Mejoras y configuraciones de macOS).
*   `examples/`: Versiones en formato de texto plano (`.txt`) para distribución y compartición segura por canales de mensajería o nube.
    - `instalar_entorno.txt`
    - `optimizar_equipo.txt`

---

## 2. Directrices de Uso de la Metodología

### 2.1. Aprovisionamiento Seguro (Fase I & II)
Al inicializar un entorno o aprovisionar una nueva máquina, debe utilizarse el instalador guiado interactivo para resolver las dependencias básicas del sistema, garantizando que el PATH y el gestor de paquetes (Homebrew) se configuren bajo un flujo secuencial libre de errores.

### 2.2. Optimización Semanal (Fase V / CPMAI)
El optimizador del equipo (`optimizar_equipo.sh`) debe ejecutarse de forma recurrente para depurar cachés temporales e innecesarias. Este script incluye:
1.  **Premortem Gate (Fase de Riesgos):** Revisa puertos en uso y entornos activos de desarrollo antes de borrar cachés críticas (npm, yarn) para prevenir bloqueos de proyectos activos.
2.  **Métricas Claras:** Calcula y expone los GB exactos de disco recuperados como evidencia de éxito de la tarea.

### 2.3. Autenticación y Seguridad (Fase IV)
Toda interacción con repositorios remotos debe realizarse estrictamente por SSH (criptografía Ed25519) enlazado al Llavero de macOS para evitar la exposición de credenciales y tokens en texto plano.

### 2.4. Integración de Habilidades de Orquestación (Clarificación e Interacción)
Para garantizar la seguridad operacional en la terminal del usuario, la ejecución de esta metodología debe estar vinculada obligatoriamente a habilidades de gobernanza:
1.  **Activación de `clarifica-una-a-una`:** Antes de instalar software en lote, modificar variables de entorno globales en `.zshrc` o aplicar configuraciones de sistema defaults de macOS, el agente debe evaluar ambigüedades. Si hay alternativas de stack o versiones, se debe invocar obligatoriamente a la skill `clarifica-una-a-una` para hacer preguntas de opción múltiple una a la vez al desarrollador antes de escribir archivos o ejecutar comandos.
2.  **Uso de `premortem`:** Antes de proponer comandos de purga profunda en el disco o en la memoria del sistema, se debe correr un análisis rápido de fallas (Premortem) para asegurar que el sistema no interrumpa servicios locales críticos activos (ej: bases de datos o servidores locales de desarrollo).
3.  **Uso de `/refutar`:** Antes de construir, planear o reportar sobre un *claim heredado* (una cifra, un "ya funciona/live", un dato de otro agente o reporte, o un supuesto sobre el modelo/herramienta), se debe intentar **refutarlo primero**: re-correr la query, el comando E2E, o la fuente primaria. Es un **gate, no un caveat** — el intento de refutar va ANTES y bloquea lo que se construye encima. *Anti-racionalización*: antes de incriminar el modelo o la herramienta por una falla, refutar la atribución; muchas veces la causa raíz fue indisciplina metodológica (no leer, no premortem), no la capacidad del modelo.

### 2.5. Gate de Arranque (leer antes de operar)
Antes de operar en cualquier sistema documentado (repositorio con `CLAUDE.md`, `docs/` o manuales técnicos, memoria de sesiones previas), el **paso 0 obligatorio** es:
1.  Leer el `CLAUDE.md` del sistema + los manuales en `docs/` + la memoria relevante del tema.
2.  Cruzar la memoria contra la fuente: si un método documentado parece vigente, verificarlo contra el script/manual real (`/refutar` si hay duda).
3.  Solo después de leer, actuar.

*Lección (2026-07):* tratar la memoria como "recordatorio de fondo" y operar a ciegas generó desvíos evitables (improvisar sin leer el pipeline homologado, deployar sin leer que el script hace `rm -rf`). La metodología debe ser **gate determinista**, no opt-in: lo opt-in se omite bajo presión de entrega. Métrica: ≤1 desvío evitable por intervención (baseline: 4 en una sesión sin gate).

---

## 3. Variante Linux

Para entornos **Linux (Ubuntu/Debian)** existe un repo hermano con los scripts equivalentes
(apt + NodeSource, `ss`, `free`, `~/.cache`) y la doctrina CPMAI/Premortem consolidada:

👉 [`varelaia/metodologia-terminal-linux`](https://github.com/varelaia/metodologia-terminal-linux)

Selecciona la variante por SO: `uname -s` → `Darwin` usa este repo; `Linux` usa el hermano.
