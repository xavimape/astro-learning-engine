# 🚀 Astro Learning Engine

<div align="center">

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=for-the-badge&logo=astro&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_AI-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-22c55e?style=for-the-badge)

**Sistema de aprendizaje y construcción eficiente con Astro + Claude AI.**  
Aprende más rápido. Construye más eficiente. Reutiliza tu conocimiento.

[Inicio rápido](#-inicio-rápido) · [Modos de uso](#-modos-de-uso) · [Sistema de snapshots](#-sistema-de-snapshots) · [Contribuir](#-contribuir)

</div>

---

## ¿Qué es Astro Learning Engine?

Astro Learning Engine es un sistema de prompts estructurado que convierte a Claude AI en un tutor y constructor especializado en [Astro](https://astro.build). Está diseñado para maximizar la eficiencia del aprendizaje: **menos tokens, más conocimiento reutilizable**.

El sistema introduce un formato de memoria llamado **ASTRO_SNAPSHOT** que permite documentar conceptos de forma compacta y reutilizarlos en sesiones futuras sin repetir explicaciones.

---

## ✨ Características

- **4 modos de operación** — `learn`, `build`, `optimize`, `recall`
- **Control de tokens** — reglas estrictas de eficiencia en cada respuesta
- **Memoria reutilizable** — sistema de snapshots para no reexplicar conceptos
- **Quickstart con snapshots** — carga tu conocimiento previo y salta el roadmap
- **Modo BUILD estricto** — salida directa: árbol de archivos + comandos + código
- **Fuentes oficiales** — únicamente [docs.astro.build](https://docs.astro.build/es/tutorial/) y el repositorio oficial de Astro

---

## 📁 Estructura del proyecto

```
astro-learning-engine/
├── prompts/
│   └── prompt_master.txt       # Prompt principal del sistema
├── snapshots/
│   ├── template.md             # Plantilla base de ASTRO_SNAPSHOT
│   └── example.md              # Ejemplo real de snapshot (routing básico)
├── examples/
│   └── build_example.txt       # Ejemplo de sesión en modo BUILD
└── README.md
```

---

## ⚡ Inicio rápido

### 1. Clonar el repositorio

```bash
git clone https://github.com/xavimape/astro-learning-engine.git
cd astro-learning-engine
```

### 2. Cargar el prompt en Claude

Abre `prompts/prompt_master.txt`, copia su contenido completo y pégalo como primer mensaje en una sesión de Claude (web, API o Claude Code en VS Code).

### 3. Elegir modo de operación

El sistema te pedirá que elijas un modo al iniciar:

| Modo | Descripción |
|------|-------------|
| `learn` | Aprende conceptos paso a paso con snippets y ejercicios |
| `build` | Construye proyectos usando snapshots ya guardados |
| `optimize` | Mejora y compacta tu base de conocimiento |
| `recall` | Lista todos los snapshots disponibles en memoria |

### 4. Guardar tus snapshots

Al final de cada sesión, copia los bloques `[ASTRO_SNAPSHOT]` generados y guárdalos como archivos `.md` en la carpeta `/snapshots/`.

---

## 📖 Modos de uso

### Modo `learn`

Cada iteración entrega exactamente:
- ✅ 1 concepto (≤ 5 líneas de explicación)
- ✅ 1 ejemplo funcional
- ✅ 1 ejercicio práctico
- ✅ 1 `[ASTRO_SNAPSHOT]` generado automáticamente

El sistema se **detiene después de cada concepto** y espera tu confirmación para avanzar al siguiente.

### Modo `build`

Salida estrictamente en este formato (sin explicaciones):

```
1. Árbol de archivos
2. Comandos de instalación
3. Archivos clave (1 snippet por archivo)
```

**Ejemplo de prompt para modo build:**

```
modo build
usar snapshots: routing-basic, layouts-basic
crear: portfolio personal con 3 páginas
```

### Modo `recall`

Lista todos los snapshots cargados en memoria con sus `id` y `tags` para referencia rápida.

### Modo `optimize`

Analiza los snapshots existentes, elimina redundancias y genera `[ASTRO_SUPER_SNAPSHOT]` cada 3-5 snapshots relacionados.

---

## 🧠 Sistema de Snapshots

Los snapshots son el núcleo del sistema. Son bloques de conocimiento compactos y reutilizables.

### Formato de un snapshot

```
[ASTRO_SNAPSHOT]
id:            # Identificador único (ej: routing-basic)
concepto:      # Nombre del concepto
explicación:   # Descripción en ≤ 3 líneas
patrón:        # Caso de uso típico
snippet:       # Código mínimo funcional
uso_directo:   # Para qué sirve exactamente
dependencias:  # Otros snapshots requeridos (si aplica)
tags:          # Palabras clave para búsqueda
[/ASTRO_SNAPSHOT]
```

### Ejemplo real

```
[ASTRO_SNAPSHOT]
id: routing-basic
concepto: Routing y páginas
explicación: Astro usa /src/pages para rutas. Cada archivo .astro es una ruta automática.
patrón: crear página estática rápida
snippet:
  src/pages/about.astro:
  ---
  ---
  <h1>About</h1>
uso_directo: crear páginas simples sin configuración adicional
dependencias:
tags: routing, pages, estático
[/ASTRO_SNAPSHOT]
```

### Quickstart con snapshots existentes

Si ya tenés snapshots de sesiones anteriores, incluilos en tu primer mensaje y el sistema saltará el roadmap inicial:

```
[pegar tus snapshots aquí]

modo build
crear: landing page con blog integrado
```

---

## 🛠️ Requisitos

- Acceso a [Claude AI](https://claude.ai) (web, API o Claude Code)
- Opcional: VS Code con extensión Claude Code para flujo integrado

No se requiere instalación de dependencias. El sistema es 100% prompt-based.

---

## 📂 Fuentes oficiales

El sistema solo utiliza documentación verificada:

- 📘 [Tutorial oficial de Astro (ES)](https://docs.astro.build/es/tutorial/)
- 💻 [Repositorio demo del tutorial](https://github.com/withastro/blog-tutorial-demo)

---

## 🧪 Ejemplos reales

Proyectos generados con Astro Learning Engine usando modo BUILD:

| Proyecto | Descripción | Snapshots usados |
|----------|-------------|-----------------|
| [cv-ficticio-astro](https://github.com/xavimape/cv-ficticio-astro) | CV web ficticio con 3 páginas, layout compartido y estilos propios | `routing-basic` |

> ¿Generaste algo con este sistema? Abrí un PR y agregá tu proyecto a la tabla.

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Si desarrollaste snapshots útiles o mejoras al prompt master, abrí un Pull Request.

1. Fork del repositorio
2. Creá tu rama: `git checkout -b feat/mi-snapshot`
3. Commiteá tus cambios: `git commit -m 'feat: add layout-slot snapshot'`
4. Push: `git push origin feat/mi-snapshot`
5. Abrí un Pull Request

---

## 📄 Licencia

Copyright © 2026 [xavimape](https://github.com/xavimape). Todos los derechos reservados sobre el diseño del sistema, la arquitectura de prompts y el formato ASTRO_SNAPSHOT.

Distribuido bajo licencia **MIT** — podés usar, copiar, modificar y distribuir este proyecto libremente, siempre que se mantenga el aviso de copyright original. Ver [`LICENSE`](LICENSE) para el texto completo.

> **Nota sobre los proyectos generados:** El código producido por el modo BUILD pertenece a quien lo genera. Astro Learning Engine es el sistema; tu proyecto es tuyo.

---

<div align="center">

Copyright © 2026 **[xavimape](https://github.com/xavimape)** · Powered by [Astro](https://astro.build) + [Claude AI](https://claude.ai)

</div>
