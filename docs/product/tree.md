# lernja — árbol de producto

Última revisión: 2026-12-09

## Estado de creencias

| # | Creencia | Alcance | Riesgo | Estado |
|---|----------|---------|--------|--------|
| 1 | Alumnos tienen acceso a sus exámenes calificados | [product] | [viability] | sin tocar (nueva) |
| 2 | Alumnos sin apoyo fuera de clase | [product] | [value] | weakened (entrevistas 2026-12-09) |
| 3 | Padres sin presupuesto para clases particulares | [product] | [viability] | weakened (entrevistas 2026-12-09) |
| 4 | Profesores recomendarían la app | [product] | [value] | sin tocar |
| 5 | Ciclo error → ejercicio usado activamente | [product] | [value] | sin tocar |
| 6 | Duolingo no es referencia de precio válida | [product] | [value] | weakened (entrevistas 2026-12-09) |
| 7 | Práctica en formato de examen y alineada reduce puntos perdidos | [opportunity: reforzamiento-pertinente] | [value] | sin tocar (reformulada 2026-12-09) |
| 8 | Padres pagan mensual tras diagnóstico y retienen 2+ meses | [opportunity: reforzamiento-pertinente] | [viability] | sin tocar (reformulada 2026-12-09) |
| 9 | Alumnos saben qué entra y lo capturan sin ayuda | [feature: practica-formato-examen] | [value] | sin tocar (nueva) |
| 10 | Alumnos completan 2 sesiones sin recordatorios | [feature: practica-formato-examen] | [usability] | sin tocar (nueva) |
| 11 | Padre sin alemán entiende el diagnóstico | [feature: diagnostico-padre] | [value] | sin tocar (nueva) |

Creencias confirmadas: 0 · contradichas: 0 · debilitadas: 3 · sin tocar: 8

## Personas

| Archivo | Tipo | Validación |
|---------|------|------------|
| mariana-ortega.md | primary | derived — 3–4/8 alumnos + encuesta |
| emilio-garza.md | secondary | derived — 3/8 alumnos |
| gabriela-trevino.md | tertiary | derived — 3/4 padres + encuesta |
| joaquin-leal.md | negative | derived — 2/8 alumnos + encuesta |
| hector-salinas.md | negative | derived, low-confidence — 1/4 padres |
| andres-villanueva.md | primary | synthetic — fuera de reforzamiento-pertinente; sin contraste real |
| patricia-gutierrez.md | tertiary | synthetic — tipo corregido por evidencia (gabriela-trevino.md) |
| marco-fischer.md | tertiary | synthetic — sin contraste real (no se ha entrevistado a profesores) |
| diego-morales.md | negative | synthetic |
| sofia-reyes.md | primary | synthetic — retirada 2026-12-09, reemplazada por mariana-ortega.md |

## Oportunidades

| Slug | Estado | Research primario | Soluciones |
|------|--------|-------------------|------------|
| reforzamiento-pertinente | active (reencuadrada 2026-12-09) | 12 entrevistas reales + encuesta n=36 | testing-several: BC `practica-formato-examen` + D `diagnostico-padre`; A y E parked |

## Pendientes prioritarios

1. **Diseñar los tests de BC y D** — concierge para #7 y preventa con padres para #8
   → `/design-solution-tests opportunities/reforzamiento-pertinente/solutions.md`
2. **Creencia #1 sin probar** — acceso a exámenes calificados; decide si A vuelve a competir
   → pedir foto del último examen a los 10 alumnos opt-in
3. **Profesores sin entrevistar** — creencia #4 abierta; decide si E entra como canal → `/design-interview`
4. **Andrés fuera de la oportunidad** — adultos autónomos sin oportunidad propia ni evidencia real

## Patrón de esta revisión

La evidencia real reencuadró el problema hacia formato y alineación con la clase, reemplazó
las personas sintéticas del segmento por derivadas y llevó dos alternativas a testing. Ninguna
tiene aún evidencia sobre la solución: el siguiente paso es `/design-solution-tests`.
