# Skills Back Automation

Bienvenido al repositorio de **Skills Back Automation**. Este proyecto actúa como una fuente centralizada de verdad y conocimiento (conocido como *skills*) para los asistentes de inteligencia artificial que interactúan con nuestro código.

A través de este repositorio, estandarizamos las reglas de negocio, la arquitectura, los límites de los proyectos y las mejores prácticas de codificación para asegurar que cualquier agente de IA genere código adherido a nuestras normas.

## 🧠 ¿Qué es una Skill?

Una **Skill** es un archivo Markdown estructurado que documenta una regla, convención o fragmento crítico de conocimiento sobre el proyecto. Las inteligencias artificiales leen estos archivos para entender su entorno y actuar conforme a las expectativas del equipo.

## 🚀 ¿Cómo usar este repositorio?

### ➕ Agregar una nueva Skill

Cada nueva regla o convención debe guardarse de una manera estructurada para que los scripts automatizados y las IAs puedan encontrarlas correctamente.

Para crear una nueva skill, sigue estos pasos:

1. Dirígete al directorio `skills/` en la raíz del proyecto.
2. Crea una **nueva carpeta** con el nombre descriptivo de la habilidad (ejemplo: `mi-nueva-regla-de-arquitectura/`).
3. Dentro de esa nueva carpeta, crea un archivo llamado obligatoriamente **`SKILL.md`**.
4. Detalla todo el contexto, reglas, do's y don'ts dentro del `SKILL.md`.

La estructura resultante debería verse así:
```text
skills/
├── mi-nueva-regla-de-arquitectura/
│   └── SKILL.md
└── otra-regla-existente/
    └── SKILL.md
```

### 🔄 Sincronizar y actualizar referencias

Cuando se crea, modifica o elimina una skill en los directorios internos, es fundamental que el sistema de IA reconozca estos cambios. Para ello, utilizamos un script unificado que actualiza las referencias de todos los agentes.

Ejecuta el script de configuración desde la raíz del proyecto:

```bash
./skills/setup.sh --all
```

**¿Qué hace este script?**
Rastrea todas las carpetas dentro de `skills/`, lee los archivos `SKILL.md` y reconstruye (y enlaza) las referencias y listados para todos los ecosistemas de los asistentes:
- **Gemini** (`GEMINI.md`)
- **Claude** (`CLAUDE.md`)
- **Codex** (`CODEX.md`)
- **GitHub Copilot** (`.github/copilot-instructions.md`)

De este modo nos aseguramos de que todos los LLMs estén perfectamente sincronizados y partan de la misma base de conocimiento, sin importar cuál utilices en tu editor de código o terminal.

---

## 🤝 Contribuir a las Skills

Asegúrate de que cada `SKILL.md` sea lo más descriptivo posible. Prioriza incluir código de ejemplo y mencionar el propósito, a qué servicios específicos de este proyecto afecta y cualquier consideración técnica importante (como Prisma, Pothos, Express, etc.).

---

## 🙏 Agradecimientos

Este modelo de estructura para instruir a la Inteligencia Artificial mediante *skills* como código está fuertemente inspirado en el repositorio **Engram**. 

Un agradecimiento especial a sus creadores por la excelente arquitectura de conocimiento:
[https://github.com/Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)
