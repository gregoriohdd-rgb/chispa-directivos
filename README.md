# ✨ CHISPA Directivos y Docentes — Agent Skill (MINEDU · CNEB)

Skill abierta para Inteligencias Artificiales (**Claude, Cursor, Codex, ChatGPT y Google Gemini**) especializada en gestión escolar y evaluación formativa peruana bajo normativa del **MINEDU** y el **CNEB**.

🌐 **Sitio web de instalación (GitHub Pages):** https://gregoriohdd-rgb.github.io/chispa-directivos/  
🏫 **Plataforma web completa:** https://planificador.ugelutcubamba.edu.pe/react-app/chispa

---

## ¿Qué incluye esta Skill?

1. **🏫 PEI y PAT (II. EE. de EBR Polidocentes completas)**  
   Plantillas oficiales (Anexo 1 y Anexo 3), diagnóstico por CGE 1–5 (Resultados + FODA Condiciones + FODA Entorno), objetivos institucionales (`VERBO + CONTENIDO + CONDICIÓN`), metas SMART anualizadas a 3–5 años y programación PAT por Comités de Gestión Escolar (RM 189-2021-MINEDU).
2. **📄 Documento de Gestión (II. EE. Unidocentes, Polidocentes incompletas o Multigrado)**  
   Documento anual simplificado para II. EE. que no integran una red educativa (RVM 011-2019-MINEDU): 2 objetivos integrados en unidocente o 5 objetivos en multigrado, metas del año en curso, plan de estudios y normas de convivencia en positivo con medidas correctivas formativas.
3. **📐 Matriz Pedagógica (Directivos y Docentes · CNEB)**  
   Rúbricas analíticas por **capacidades oficiales del CNEB** con los 4 niveles de logro (`AD, A, B, C`) y propósito de aprendizaje (Secundaria) elaboradas **en base a una situación significativa**.
4. **🎯 Generador de Meta SMART (Cadena causal completa)**  
   Ciclo integrado `FODA → Diagnóstico → Objetivo → Meta SMART anualizada → Acciones PAT` interpretando correctamente la escala CNEB (`C En Inicio` = nivel más bajo).
5. **🔍 Auditoría de Instrumentos de Gestión**  
   Revisión técnica con semáforo (`🟢 Cumple / 🟡 Mejorable / 🔴 Corregir`) de borradores de PEI, PAT o Documento de Gestión.

---

## Cómo instalarla

### 1. Agentes compatibles con Agent Skills (Claude Code, Cursor, Codex, Gemini CLI, Copilot)

Instala directamente desde este repositorio de GitHub:

```bash
npx skills add gregoriohdd-rgb/chispa-directivos
```

O copia manualmente la carpeta `skills/chispa-directivos/` en el directorio de skills de tu agente:
- **Cursor:** `~/.cursor/skills/chispa-directivos/` (personal) o `.cursor/skills/chispa-directivos/` (proyecto)
- **Claude Code:** `~/.claude/skills/chispa-directivos/`

### 2. Claude web / Claude Desktop
Descarga el paquete listo [`dist/chispa-directivos-skill.zip`](dist/chispa-directivos-skill.zip) y súbelo como **Skill** o dentro de un **Claude Project**.

### 3. ChatGPT (Custom GPT)
1. Abre [`plataformas/chatgpt/instrucciones_custom_gpt.md`](plataformas/chatgpt/instrucciones_custom_gpt.md).
2. Crea un nuevo Custom GPT (*Explorar GPTs → Crear → Configurar*), pega las instrucciones y los 4 botones de inicio rápido.
3. Sube los 5 archivos de `skills/chispa-directivos/references/` en **Conocimientos (Knowledge)** y activa **Intérprete de código**.

### 4. Google Gemini (Gem)
1. Abre [`plataformas/gemini/instrucciones_gem.md`](plataformas/gemini/instrucciones_gem.md).
2. Crea un nuevo Gem en **Gestor de Gems**, pega las instrucciones y adjunta los 5 archivos de `skills/chispa-directivos/references/` (o vincúlalos desde Google Drive).

---

## Estructura del repositorio

```text
chispa-directivos/
├── index.html                                   # Portada interactiva (GitHub Pages)
├── README.md                                    # Documentación e instalación
├── LICENSE                                      # Licencia MIT
├── dist/
│   └── chispa-directivos-skill.zip              # Paquete ZIP listo para subir
├── skills/
│   └── chispa-directivos/
│       ├── SKILL.md                             # Archivo maestro estándar Agent Skill
│       └── references/
│           ├── 01_pei_pat_polidocente.md        # Guía PEI y PAT (EBR Polidocente)
│           ├── 02_documento_gestion.md          # Guía Doc. Gestión (Unidocente/Multigrado)
│           ├── 03_matriz_pedagogica_cneb.md     # Rúbricas analíticas por capacidades (CNEB)
│           ├── 04_metas_smart_cge.md            # Cadena causal y Metas SMART
│           └── 05_fuentes_y_contexto.md         # Normativa, SICRECE/SIAGIE/SíseVe y contexto
└── plataformas/
    ├── chatgpt/instrucciones_custom_gpt.md      # Adaptador listo para ChatGPT
    └── gemini/instrucciones_gem.md              # Adaptador listo para Google Gemini
```

---

## Licencia

Distribuido bajo licencia **MIT**. Libre para usar, adaptar y compartir en beneficio de directivos y docentes del Perú.
