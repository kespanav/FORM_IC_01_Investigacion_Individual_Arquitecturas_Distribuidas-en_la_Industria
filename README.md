# FORM-IC-01 — Investigación individual: arquitecturas distribuidas en la industria

**Universidad Técnica Estatal de Quevedo** — Facultad de Ciencias de la Computación — Ingeniería de Software
**Asignatura:** Aplicaciones Distribuidas · **Paralelo:** A · **Docente:** Ing. Gleiston Cicerón Guerrero Ulloa
**Estudiante:** Kenny España Vera

**Caso:** Airbnb — migración del monolito en Ruby on Rails (*Monorail*) a una arquitectura orientada a servicios (SOA).
**Estilo arquitectónico:** Arquitectura Orientada a Servicios (SOA).

## Estructura del repositorio

| Archivo / carpeta | Contenido |
|---|---|
| `main.tex` | Documento principal: carátula, análisis de 1 página, referencias y anexo de evidencias |
| `referencias.bib` | Base bibliográfica (biblatex, estilo IEEE) |
| `img/` | Capturas de la fuente principal con fragmentos subrayados/anotados |
| `main.pdf` | PDF compilado del análisis |
| `sga/entrega-sga.tex` | Hoja de 1 página para subir al SGA (datos + URL del repositorio) |
| `VERIFICACION_REFERENCIAS.md` | Registro de la verificación de cada DOI |

## Instrucciones de compilación

- **Compilador:** `pdflatex`
- **Procesador de bibliografía:** `biber` (no `bibtex`)
- **Archivo principal:** `main.tex`

### Orden de comandos

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

Hoja del SGA (no usa bibliografía):

```bash
cd sga
pdflatex entrega-sga.tex
```

### Dependencias

Distribución LaTeX: **MiKTeX** (Windows) o **TeX Live 2023+** (Linux/macOS), con estos paquetes:

`inputenc`, `fontenc`, `babel` (spanish), `newtx` (fuente Times New Roman: `newtxtext`, `newtxmath`), `microtype`,
`csquotes`, `geometry`, `setspace` (interlineado 1,5), `graphicx`, `xcolor`, `enumitem`, `titlesec`, `float`, `caption`,
`hyperref`, `biblatex` + `biblatex-ieee` y el programa `biber`
(su versión debe coincidir con la de `biblatex`).

En MiKTeX los paquetes que falten se instalan automáticamente en la primera compilación.
En Overleaf: subir `main.tex`, `referencias.bib` e `img/`, y en *Menu → Compiler* elegir **pdfLaTeX** (Overleaf ejecuta biber solo).

## Fuentes

- Fuente oficial del caso: S. Liu (Airbnb), *Airbnb at Scale: From Monolith to Microservices*, InfoQ / QCon Plus, 2023.
  <https://www.infoq.com/presentations/airbnb-scalability-transition/>
- 3 referencias académicas de 2021–2023 con DOI verificado (ver `VERIFICACION_REFERENCIAS.md`).

## Declaración de uso de inteligencia artificial

Se utilizó la herramienta de inteligencia artificial Claude Opus 5.5 para generar el código LaTeX de este documento
y para apoyar la búsqueda de fuentes confiables. Todas las fuentes fueron verificadas personalmente por el autor.
