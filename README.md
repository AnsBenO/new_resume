# Resume Project

This project keeps reusable LaTeX templates separate from profile and language content.

## Editing rules

Before modifying any CV or resume source or content, read [RESUME_RULES.md](./RESUME_RULES.md). The rules in that file are permanent and must be followed by all human and AI contributors.

## Project structure

- `assets/` - Fonts and other resume assets.
- `templates/standard/` - Shared Standard CV LaTeX setup.
- `templates/europass/` - Shared Europass CV LaTeX setup.
- `content/customer-service/` - Customer Service profile content by language.
- `content/it-operations/` - IT Operations profile content by language.
- `content/software-development/` - Software Development profile content by language.
- `main/standard/` - Compilable Standard CV entry points.
- `main/europass/` - Compilable Europass CV entry points.
- `build/standard/` - Generated Standard CV PDFs and auxiliary files.
- `build/europass/` - Generated Europass CV PDFs and auxiliary files.
- `build/legacy/` - Generated files and PDFs preserved from the original project layout.
- `archive/originals/` - Unchanged copies of the original working `.tex` files.

## Editing CV content

Edit profile-specific text under `content/<profile>/`. Use the language suffix (`en`, `fr`, or `es`) to identify translations. Adaptations should preserve the existing facts and protected information.

Formatting and custom commands are maintained in `templates/standard/template.tex` or `templates/europass/template.tex`. Entry points in `main/` combine a template with profile content.

The original root `.tex` files are preserved unchanged as migration baselines. Update the migrated content through `main/` and `content/` rather than editing the original copies.

## Existing CV mapping

- English and French Standard CV files map to the Software Development profile.
- English and French Europass CV files map to the Software Development profile.
- The Spanish Europass CV maps to the Customer Service profile because it is the existing customer-facing Spanish profile.
- English and French Customer Service Europass adaptations are available alongside the existing Spanish Customer Service source.
- No IT Operations CV source existed in the original project, so `content/it-operations/` is reserved for a future source grounded in verified facts rather than inferred experience.

## Compiling

The project uses LuaLaTeX through `latexmk`. Run each command from the project root:

```bash
latexmk -lualatex -outdir=build/standard -jobname=software-development-en-standard main/standard/software-development-en.tex
latexmk -lualatex -outdir=build/standard -jobname=software-development-fr-standard main/standard/software-development-fr.tex

latexmk -lualatex -outdir=build/europass -jobname=software-development-en-europass main/europass/software-development-en.tex
latexmk -lualatex -outdir=build/europass -jobname=software-development-fr-europass main/europass/software-development-fr.tex
latexmk -lualatex -outdir=build/europass -jobname=customer-service-en-europass main/europass/customer-service-en.tex
latexmk -lualatex -outdir=build/europass -jobname=customer-service-fr-europass main/europass/customer-service-fr.tex
latexmk -lualatex -outdir=build/europass -jobname=customer-service-es-europass main/europass/customer-service-es.tex
```

To clean generated files:

```bash
latexmk -C
```

## PDF naming

Generated PDFs use:

`<profile>-<language>-<format>.pdf`

For example:

- `software-development-en-standard.pdf`
- `software-development-fr-europass.pdf`
- `customer-service-es-europass.pdf`
